# Formatting on save

Configure your editor to pipe the current buffer to `zincite fmt` and replace
it with the formatted output only when the command succeeds. This also works
for files that have not been saved yet.

After [installing Zincite](getting-started.md), configure your editor's
external formatter with the installed executable and these arguments:

```text
fmt --stdin-filepath /absolute/path/to/the/edited/model.mzn
```

The command name is `zincite`. If your editor needs an absolute path, use the
output of `command -v zincite`. If you installed the standalone `zincite-fmt`
binary instead, invoke it directly and omit `fmt`.

Send the current in-memory buffer as UTF-8 on stdin. Pass the destination path
even for an unsaved file: a `.dzn` path selects data syntax while other paths
select model syntax, and the path also sets the starting directory for
EditorConfig lookup and the filename shown in diagnostics. No input argument is
needed because the command reads stdin by default. Plain stdin without
`--stdin-filepath` uses model syntax and default settings without checking the
filesystem for configuration.

The default style uses four spaces, LF, a final newline, and a 120-column
limit. EditorConfig supplies indentation, tab width, editable line endings,
line width, final-newline and trailing-whitespace settings, and UTF-8/BOM
selection. Command-line style overrides take precedence; see `--help` for
accepted values and the [formatting style gallery](formatting-style.md) for
examples. Formatting may change between versions during the 0.x series.

## Editor recipe

1. Capture the edited buffer and its destination path when the save starts.
2. Start a fresh formatter process, passing the path as a single argument. Send
   the complete buffer on stdin and capture stdout and stderr separately.
3. Wait for the process to finish and for stdout capture to complete. On exit
   status 0, replace the buffer with captured stdout, then save it. An already
   formatted buffer produces identical bytes, and empty input produces empty
   output.
4. On a nonzero status, timeout, launch failure, or incomplete output capture,
   keep the original buffer and show stderr or the process error through the
   editor's diagnostic UI. Follow the editor's usual policy for saving that
   unchanged buffer.

Do not stream stdout directly into the buffer, merge stderr into source, or
treat a partial stdout write as success. Syntax, formatting-directive,
configuration, usage, and I/O errors exit 2, and syntax, directive, and
configuration failures emit no formatted stdout. Exit status 1 belongs to
`--check`, so use the default stdout mode for this recipe. `--write` edits
files on disk and does not format an unsaved buffer.

In a Python editor adapter, the replacement looks like this (the helper
functions belong to the editor integration):

```python
import subprocess

# buffer_bytes and destination_path come from the editor.
original = buffer_bytes
try:
    result = subprocess.run(
        [zincite_path, "fmt", "--stdin-filepath", destination_path],
        input=original, capture_output=True, timeout=30, check=False,
    )
except (OSError, subprocess.TimeoutExpired) as error:
    show_process_error(error)             # keep original
else:
    if result.returncode == 0:
        replace_buffer(result.stdout)    # complete output, including empty output
    else:
        show_diagnostics(result.stderr)  # keep original
```

`zincite_path` points to the installed executable; invoking `cargo run` on
every save would also launch Cargo. Formatting a buffer does not load includes
or run lint checks, so configure linting as a separate editor action if you
want that feedback.

## Performance

Use a release build for interactive editing. The project targets saves under
100 ms at the 95th percentile for ordinary editing cases; large generated data
can take longer. The [performance reports](../scripts/save-performance-current.md)
record the measured inputs, timings, and methodology.

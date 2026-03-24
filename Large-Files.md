# Large Files

FerrisPad handles large files with configurable thresholds to protect performance and memory.

## Thresholds

Configure in `File > Settings`:

| Threshold | Default | Behavior |
|-----------|---------|----------|
| Warning | 50 MB | Shows a warning dialog before opening |
| Read-only | 150 MB | Opens the file in read-only mode (no editing) |
| Tail mode | ~1.8 GB | Shows only the end of the file |

## Performance Features

- **Chunked syntax highlighting** — large files are highlighted in 2,000-line chunks via the FLTK event loop, keeping the UI responsive
- **Sparse checkpoints** — highlighting state is stored every 128 lines (not per-line), reducing memory usage
- **Progress dialog** — files over 100 MB show a loading progress indicator
- **Non-blocking** — highlighting never freezes the editor; it yields between chunks

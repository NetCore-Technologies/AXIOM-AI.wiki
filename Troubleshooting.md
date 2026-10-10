# Troubleshooting

## The command is not found

Verify the install and PATH:

```bash
axiom version
echo "$PATH"
```

The macOS/Linux installer uses `~/.local/bin`. Open a new shell after adding
that directory to PATH.

## The daemon will not start

Try an operating-system-selected port:

```bash
axiom daemon --host 127.0.0.1 --port 0
```

Check that the printed port is reachable and that another local process has
not already claimed a manually selected port. Stop a foreground daemon with
`Ctrl-C`.

## The website looks unstyled

For a local static check:

```bash
python3 -m http.server 8080 --directory website
```

Confirm that `website/index.html` references `styles.css` and that the browser
requests the same relative path.

## Release assets are missing

Inspect the first failing GitHub Actions step. Check the release tag, workflow
SHA, archive manifest, and `SHA256SUMS` before retagging anything.

## Reporting a problem

Include the AXIOM version, operating system, hardware, command, expected result,
actual result, and relevant output. Remove secrets and private data.

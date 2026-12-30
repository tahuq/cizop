# Using xedox

This usage guide shows how to run xedox on checksums and digests, from a one-off keysize fix check to a step in a CI job.

```sh
python -m xedox input.hash
```

Or from code:

```python
from main import run

status = run(["--report", "data.hash"])
print(status)
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

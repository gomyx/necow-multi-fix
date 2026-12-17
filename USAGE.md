# Using necow-multi-fix

This usage guide shows how to run necow-multi-fix on Dockerfiles, from a one-off multi fix check to a step in a CI job.

```sh
python -m necow-multi-fix sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

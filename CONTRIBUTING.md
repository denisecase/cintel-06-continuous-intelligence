<!--
CONTRIBUTING.md (ALL-PY-SRC-REPOS + CUSTOM)
WHY: Course projects use this short student version.
     CUSTOM on the line above tells pup-up to leave this file alone.
-->

# Working on This Project

Run these commands in a VS Code terminal, in the root project folder.
For full instructions, see the
[EPIC Workflows](https://professional-analytics.github.io/epic/).

## Set Up (Once)

```shell
uv sync
uvx prek install --force
```

## Make a Change

1. Make one small change.
2. Run the project using the commands in [README.md](./README.md).
3. Check your work:

```shell
git add .
uvx prek run --all-files
uv run python -m pytest
```

If the checks changed any files, run the commands again.

If you add a package to `pyproject.toml`, run `uv sync`.

## Save to GitHub

```shell
git add .
git commit -m "describe your change here"
git push -u origin main
```

## Preview the Documentation

```shell
uv run python -m zensical serve
```

Open <http://localhost:8000>. Press `Ctrl+c` to stop.

## Check Types (Optional)

```shell
uv run ty check
```

## If the Terminal Shows `>>>` or `...`

You started Python by accident.
Press `Ctrl+c`, then type `exit()` and press Enter.

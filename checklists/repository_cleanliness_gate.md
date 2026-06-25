# Repository Cleanliness Gate

Apply this gate before packaging or delivering a project.

## Must exclude

- `.git/`
- `.svn/`
- `.hg/`
- `__pycache__/`
- `.pytest_cache/`
- `.mypy_cache/`
- `.ruff_cache/`
- `.tox/`
- `.nox/`
- `.coverage`
- `htmlcov/`
- `node_modules/`
- `.next/`
- `.nuxt/`
- `.vite/`
- `dist/` unless intentionally required
- `build/` unless intentionally required
- `target/` unless intentionally required
- virtual environments such as `.venv/`, `venv/`, `env/`
- `.DS_Store`
- `Thumbs.db`
- temporary files
- editor swap files
- credentials
- API keys
- `.env` files unless intentionally provided as `.env.example`
- machine-specific paths
- unrelated downloaded files

## Must include

- source files required to run the project
- tests or validation files
- README
- AGENTS.md
- project configuration files
- docs needed to understand or regenerate the project
- examples or sample data only when intentionally required and safe

## Final cleanliness statement

The final response should include a statement such as:

```text
Repository cleanliness gate applied. The package excludes cache directories, dependency directories, virtual environments, credentials, secrets, and unrelated local artifacts.
```

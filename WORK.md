---
this_file: WORK.md
---

# Work log

- The release helper passes the local wheel and sdist to `pypi-upload.yml`. Both passed Twine checks in the package build and upload dry run. Actionlint and ShellCheck passed. PyPI publisher registration is an owner action.
- The strict fly-january 0.2.1 build passed with zero warnings. The rebuilt release guide and search index describe Trusted Publishing.
- Python 3.13 tests reproduced the two Blender still-render aborts. Pytest recorded 78 passed, 2 failed, 3 pygfx skips and 2 slow tests deselected. Playwright was excluded before collection. Ruff passed.
- Five open items remain in `TODO.md`, with verification steps in `PLAN.md`.

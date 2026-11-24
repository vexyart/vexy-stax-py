<!-- this_file: PLAN.md -->

# Plan

- **Scene format.** Check the Python and JavaScript readers with version 1 and an unsupported version against `SPEC.md`. Link the existing reader comparison in `src_docs/md/browser.md` from `scene-format.md` and record any differences there.
- **Renderer dependencies.** Split the heavy dependencies into extras and document the usual renderer installation. Check that a clean base install can run `overlay` and `dir2scene` without pygfx, OpenCV or Playwright, then check each renderer with its dependencies installed.
- **Type checking.** Make mypy available in the CI environment and run `uv run mypy src`. Verify the step on a pull request.
- **Python 3.13.** Check that the locked renderer dependencies install on the Ubuntu runner and that the 3.13 test job passes alongside 3.12.
- **Geometry parity.** Have both implementations read the same scene fixture and compare their serialized geometry vectors byte for byte.

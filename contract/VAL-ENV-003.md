# VAL-ENV-003: Resolution is limited to the supported machine family

Surface: artifact.
Needs: project metadata, current Apple-silicon macOS host, and installed `uv`.
Behavior: Project configuration limits universal resolution and required binary availability to Darwin arm64, matching the README's Apple-silicon boundary; the lock remains current on the live target.
Evidence: `pyproject.toml` marker inspection, `uname -m`, `sw_vers`, and successful `uv lock --check` output.
Fail: The configured environment includes unsupported OS/architectures, omits Darwin arm64 wheel coverage, or the lock is stale.
Scope: macOS-version compatibility is bounded by the committed wheels and verified only on the live host.

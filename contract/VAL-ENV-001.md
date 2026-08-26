# VAL-ENV-001: Supported environment installs from the committed lock

Surface: cli.
Needs: Apple-silicon macOS host, installed `uv`, no pre-existing `.venv`, and committed `pyproject.toml` and `uv.lock`.
Behavior: The repository-local Python request selects CPython 3.12; `uv lock --check` passes; a fresh `uv sync --locked` installs the committed resolution; `uv pip check` reports a consistent environment; no tracked file changes.
Evidence: Before/after `.venv` state and `uv.lock` SHA-256 digest; exact commands, stdout/stderr, exit codes, `python --version`, `uname -m`, `sw_vers`, dependency-consistency output, and changed-path inventory.
Fail: The sync changes the lock digest, selects another Python minor, fails to install, leaves inconsistent dependencies, or changes an existing tracked file.
Scope: No claim about Intel Macs, other operating systems, hosted runtimes, or GPU training performance.

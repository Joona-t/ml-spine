# VAL-ENV-002: Unsupported Python fails at the project boundary

Surface: cli.
Needs: committed Python constraint and an installed CPython 3.14 interpreter.
Behavior: An explicit locked sync request using Python 3.14 exits nonzero because the project requires Python 3.12, before dependency installation or environment mutation.
Evidence: Exact negative-probe command, stderr, exit code, absence of dependency-resolution/install output, and invariant `uv.lock` SHA-256 digest.
Fail: Python 3.14 is accepted, dependency resolution or installation begins, the lock changes, or the command exits zero.
Scope: This proves only the declared unsupported-interpreter boundary.

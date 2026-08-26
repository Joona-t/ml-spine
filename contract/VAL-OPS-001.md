# VAL-OPS-001: First-use operational effects and cleanup are explicit

Surface: cli.
Needs: README environment runbook and candidate diff.
Behavior: The runbook separates the system-level SWIG prerequisite from project bootstrap; names package/Python network downloads, uv cache and `.venv` writes, shell-only environment changes, Trackio storage/listener behavior, and cleanup; every project runtime probe uses `uv run --locked`; validation does not start a listener, deploy, sync, publish, or change an external service.
Evidence: README source inspection; before/after tracked status, `.venv`, `.trackio`, relevant environment-variable names, listener inventory, validation command log, and unchanged `uv.lock` digest across the complete sequence.
Fail: A mutation or network/service effect is hidden, a persistent shell/profile change is implied, validation starts a listener or external action, or cleanup guidance can delete tracked work.
Scope: `brew install swig` is documented as an explicit prerequisite and is not executed by this mission.

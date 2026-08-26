# VAL-RUNTIME-004: Trackio runtime is importable without starting a service

Surface: cli.
Needs: VAL-ENV-001 and the synced project environment.
Behavior: The documented Trackio check imports the library and prints its version without starting `trackio show`, opening a listener, syncing, or writing experiment data.
Evidence: Exact command, stdout/stderr, exit code, and before/after listener and `.trackio` state.
Fail: Import fails, a listener starts, experiment data is written, or any remote action occurs.
Scope: Import smoke only; dashboard and remote behavior are not validated.

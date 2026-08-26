# VAL-RUNTIME-003: MLX runtime is usable

Surface: cli.
Needs: VAL-ENV-001 and the synced project environment.
Behavior: The documented MLX check imports the runtime, evaluates a minimal array operation on the default device, and prints version/device diagnostics.
Evidence: Exact command, stdout/stderr, and exit code.
Fail: Import, evaluation, or device reporting fails.
Scope: Runtime smoke only; no model, training, or performance claim.

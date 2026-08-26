# VAL-RUNTIME-002: LunarLander lifecycle is usable

Surface: cli.
Needs: VAL-ENV-001 and the synced project environment.
Behavior: The documented Gymnasium check creates `LunarLander-v3`, resets it with a fixed seed, validates the initial observation shape, closes the environment in all cases, and prints the Gymnasium version.
Evidence: Command source inspection plus exact stdout/stderr and exit code.
Fail: Construction/reset/shape validation fails, cleanup is not guaranteed, or the command exits nonzero.
Scope: Environment lifecycle smoke only; no RL correctness or performance claim.

# VAL-RUNTIME-001: Torch accelerator preflight fails closed

Surface: cli.
Needs: VAL-ENV-001 and a synced project environment.
Behavior: The documented Torch command prints its version and exits zero only when MPS is available; the check contains an explicit nonzero failure guard rather than merely printing a Boolean.
Evidence: Command source inspection plus exact stdout/stderr and exit code on the live host.
Fail: An unavailable MPS result can exit zero, the version is absent, or the live MPS check fails.
Scope: Accelerator availability smoke only; no training correctness or performance claim.

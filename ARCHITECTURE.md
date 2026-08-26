# ML Spine architecture and reliability plan

## System boundary

`ml-spine` is a documentation-led learning system, not a package or service.
The README is the curriculum and operator runbook; `pyproject.toml` and
`uv.lock` define the executable environment; each week contains learner-written
artifacts and a short result record; git tags are completion provenance.

The supported runtime is an Apple-silicon Mac using CPython 3.12. Exercise code,
correctness checks, and training loops remain learner-authored. This mission may
change configuration and documentation, but will not add exercise code, shared
helpers, a framework, CI, a service, or a deployment surface.

## Problems found

- The README says Python 3.12, while project metadata accepts Python 3.14. A
  locked Python 3.14 dry-run fails because Box2D has no compatible artifact.
- `uv sync` may refresh dependency resolution instead of proving the committed
  lock is reproducible.
- The current environment checks can print an unhealthy result and still exit
  successfully, and the Gym environment is not reset or closed.
- Weekly results do not yet require the exact command, seed, device, data
  provenance, or a learner-written correctness check.
- Trackio can be redirected to a remote server or Space by inherited
  environment variables, while common credential files are not ignored.

## Implementation plan

1. Constrain project metadata to CPython 3.12, add a repository-local Python
   version request, declare the Apple-silicon resolution boundary, and refresh
   the lockfile.
2. Replace the bootstrap with a lock-preserving flow and fail-closed runtime
   gates. State system mutations, local writes, and cleanup explicitly.
3. Add result-provenance fields to the weekly notes contract without creating
   or solving any learner exercise.
4. Default Trackio storage to the repository-local ignored directory, keep
   remote logging outside this mission, and ignore common secret files.

## Success criteria

- `uv lock --check` and a fresh `uv sync --locked` exit 0 on the documented
  target without changing tracked files; dependency consistency also passes.
- An explicit Python 3.14 sync is rejected by the project Python constraint,
  before dependency installation.
- Fresh environment gates fail on unavailable MPS and pass only after Torch,
  LunarLander reset/close, MLX, and Trackio are usable.
- A synthetic `.env` and private-key filename are ignored, with no real secret
  values introduced or printed.
- `w01-micrograd/NOTES.md` records the reproducibility fields required by the
  tutor contract, while the mission adds no `.py` or `.ipynb` files.
- First-use instructions name package-registry downloads, global and
  repository-local writes, environment changes, listener behavior, and
  cleanup; no external service is created or changed by validation.

## Deferred and unproven

No learner artifact exists yet, so model correctness, training convergence,
performance, and learning outcomes are outside this upgrade and remain
unproven. Remote Trackio, hosted dashboards, external datasets, and deployment
are opt-in boundaries and are not exercised by this mission.

# VAL-BOUNDARY-001: Mission preserves the learner-only implementation boundary

Surface: artifact.
Needs: `CLAUDE.md`, baseline `1e43323`, and the complete candidate diff.
Behavior: The mission changes only documentation, environment configuration, the lockfile, and blank notes prompts; it preserves learner content and adds no exercise implementation, correctness implementation, shared helper, script, notebook, CI, Makefile, framework, service, or progress tool, and every week remains at or below the three-file `.py`/`.ipynb` cap.
Evidence: Complete changed-file inventory, extension/type inventory, per-week `.py`/`.ipynb` counts, and diff inspection mapped to every applicable `CLAUDE.md` prohibition.
Fail: Any prohibited artifact or AI-authored learner value/result appears, existing learner content changes, or the diff touches a path outside `ml-spine`.
Scope: Configuration and documentation guardrails requested by the mission are allowed.

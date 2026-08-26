# VAL-REPRO-001: Weekly results carry reproduction provenance

Surface: artifact.
Needs: existing tutor contract and W01 notes template.
Behavior: The notes contract and W01 template add blank prompts for the exact run command, seed, device, data/source version, and one learner-authored correctness check with its result; all values and conclusions remain empty for the learner.
Evidence: Source inspection of `CLAUDE.md` and `w01-micrograd/NOTES.md`, including the unchanged 500-word cap, blank learner fields, and learner-authorship boundary.
Fail: A prompt is missing, AI-authored exercise/check logic or fabricated provenance/result is supplied, existing learner content changes, or the mission adds a `.py` or `.ipynb` file.
Scope: The learner owns all values, checks, artifacts, and conclusions. This template upgrade does not claim W01 complete; the existing artifact, notes at most 500 words, README index, and `w01` tag completion chain remains unchanged and must not be satisfied or altered by this mission.

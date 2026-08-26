# ml-spine

12-week hands-on ML/RL learning spine. Every week ends in a from-scratch artifact,
built from memory after watching the source lecture — no code-alongs, no AI-written code
(see [CLAUDE.md](CLAUDE.md) for the tutor contract).

Hardware: Apple M1 Pro 16GB (MPS + MLX). Compute: local + free tiers only.

## Index

| Wk | Theme | Artifact | Key number | Status |
|----|-------|----------|------------|--------|
| 01 | Micrograd — backprop from scratch | — | — | ☐ |
| 02 | Bigram + MLP language models | — | — | ☐ |
| 03 | Backprop ninja + BatchNorm | — | — | ☐ |
| 04 | WaveNet + eigenvalues/PCA | — | — | ☐ |
| 05 | GPT from scratch | — | — | ☐ |
| 06 | BPE tokenizer (Finnish+English) | — | — | ☐ |
| 07 | REINFORCE — CartPole | — | — | ☐ |
| 08 | DQN — LunarLander | — | — | ☐ |
| 09 | PPO — LunarLander | — | — | ☐ |
| 10 | REINFORCE on my own char-GPT (KL penalty, reward hacking) | — | — | ☐ |
| 11 | DPO + GRPO from the papers | — | — | ☐ |
| 12 | MLX LoRA fine-tune capstone + retrospective | — | — | ☐ |

## Sources

Primary spine: [Karpathy Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) + from-memory rebuilds.
Reference repos: [nn-zero-to-hero](https://github.com/karpathy/nn-zero-to-hero), [micrograd](https://github.com/karpathy/micrograd), [makemore](https://github.com/karpathy/makemore), [minBPE](https://github.com/karpathy/minbpe), [nanoGPT](https://github.com/karpathy/nanoGPT).

## Resources per week

| Wk | Watch/read |
|----|------------|
| 01 | [Karpathy NN:Z2H L1 — micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0); [3B1B Essence of Calculus](https://www.3blue1brown.com/topics/calculus) ch.3–4 + ch.11; [Khan multivariable derivatives](https://www.khanacademy.org/math/multivariable-calculus/multivariable-derivatives) |
| 02 | [NN:Z2H L2 — bigram language model](https://www.youtube.com/watch?v=PaCmpygFfXo); [NN:Z2H L3 — MLP makemore](https://youtu.be/TCH_1BHY58I); [3B1B Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) ch.4 + ch.9 |
| 03 | [NN:Z2H L4 — activations, gradients, BatchNorm](https://youtu.be/P6sfmUTpUmc); [NN:Z2H L5 — backprop ninja](https://youtu.be/q8SA3rM6ckI) (the partials gap-closer — heaviest week, protect it) |
| 04 | [NN:Z2H L6 — WaveNet](https://youtu.be/t3YJ5hKiMQ0); [3B1B EoLA eigenvectors/eigenvalues](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) |
| 05 | [NN:Z2H L7 — GPT from scratch](https://www.youtube.com/watch?v=kCc8FmEb1nY); [3B1B Attention in transformers](https://www.3blue1brown.com/lessons/attention); [nanoGPT](https://github.com/karpathy/nanoGPT) shakespeare-char |
| 06 | [NN:Z2H L8 — GPT tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE); [minBPE](https://github.com/karpathy/minbpe) exercise.md (do the exercise before reading his solution) |
| 07 | [Spinning Up RL intro](https://spinningup.openai.com/en/latest/spinningup/rl_intro.html) parts 1–3 (docs only); [Sutton & Barto RL book](http://incompleteideas.net/book/the-book-2nd.html) ch.3 + 13.1–13.4 |
| 08 | [Sutton & Barto RL book PDF](http://incompleteideas.net/book/RLbook2020.pdf) ch.6.1–6.5; [CleanRL dqn.py](https://github.com/vwxyzjn/cleanrl/blob/master/cleanrl/dqn.py) only AFTER own attempt |
| 09 | [Spinning Up PPO](https://spinningup.openai.com/en/latest/algorithms/ppo.html) + GAE; [37 Implementation Details of PPO](https://iclr-blog-track.github.io/2022/03/25/ppo-implementation-details/) debugging checklist |
| 10 | [Hugging Face RLHF overview](https://huggingface.co/blog/rlhf) — then pure implementation on the W5 model |
| 11 | [DPO paper — Rafailov et al. 2023](https://arxiv.org/abs/2305.18290); [DeepSeekMath paper](https://arxiv.org/abs/2402.03300) §4 (GRPO) |
| 12 | [MLX LM fine-tuning docs](https://github.com/ml-explore/mlx-lm/blob/main/README.md#fine-tuning) + [MLX LoRA examples](https://github.com/ml-explore/mlx-examples/tree/main/lora); [MIT OCW 18.06 L29 — SVD](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/lecture-29-singular-value-decomposition/) |

## Environment

Supported target: Apple-silicon macOS (Darwin arm64) with CPython 3.12, as
requested by `.python-version`. `brew install swig` is the explicit
system-level prerequisite. The first locked sync may download CPython and
packages from their registries; uv may write its user cache, and the project
may write the ignored repository-local `.venv` and `.trackio`. It does not
rewrite `uv.lock` or mutate a shell profile.

```bash
brew install swig
uv lock --check
uv sync --locked              # Python 3.12, torch (MPS), gymnasium[box2d], mlx, mlx-lm, trackio

# Current-shell-only local tracking and MPS fallback; these do not edit a profile.
export PYTORCH_ENABLE_MPS_FALLBACK=1
export TRACKIO_DIR="$PWD/.trackio"
unset TRACKIO_SPACE_ID TRACKIO_SERVER_URL TRACKIO_WRITE_TOKEN

# Fail-closed runtime gates:
uv pip check
uv run --locked python -c "import torch; print(torch.__version__); raise SystemExit(0 if torch.backends.mps.is_available() else 1)"
uv run --locked python -c "import atexit, gymnasium as gym; print(gym.__version__); env = gym.make('LunarLander-v3'); atexit.register(env.close); obs, _ = env.reset(seed=0); assert obs.shape == (8,), obs.shape; env.close()"
uv run --locked python -c "import importlib.metadata as metadata; import mlx.core as mx; x = mx.array([1, 2]); y = mx.sum(x); mx.eval(y); print(metadata.version('mlx'), mx.default_device(), y.item())"
uv run --locked python -c "import importlib.metadata as metadata; import trackio; print(metadata.version('trackio'))"
```

Each gate must exit successfully; an unavailable capability or failed lifecycle
check is an immediate stop. These are runtime checks, not learner correctness
tests. Joona owns every exercise-specific correctness check and result.

Tracking is local-only for this spine. After the exports above, use
`import trackio as wandb; wandb.init(project="ml-spine")` when an exercise needs
tracking. `trackio show` starts a local listener and may write dashboard data
under `TRACKIO_DIR`; stop that process when finished. Remote sync, Spaces, and
hosted servers require a separate future decision and are out of scope here.
For safe cleanup, stop `trackio show` first. The `.venv` is reproducible and may
be removed only after confirming that the command is running from this exact
repository path. Retain `.trackio` or back it up before any intentional discard:
it may contain valuable experiment history. Do not delete `.trackio` as routine
cleanup; discard it only when the learner explicitly chooses to lose that
history, then rerun the locked bootstrap when needed.

## Rules

- One repo. Single-file scripts/notebooks. No frameworks, no meta-tools (urges → [IDEAS.md](IDEAS.md)).
- Week done = artifact runs + NOTES.md (≤500 words) + index row above + git tag `wNN`.
- If a week slips: CUT scope (cut list lives in the plan), never extend.
- Fallbacks pre-committed: W9 PPO stall → annotated own-PPO vs CleanRL bug-autopsy diff.

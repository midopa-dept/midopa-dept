English · [한국어 (Korean)](README.ko.md)

# midopa-dept

Security practitioner, educator, and independent researcher. I build agent runners and verification harnesses for local models, and publish open textbooks and measurement records.

- Blog: [midopa-dept.github.io](https://midopa-dept.github.io) *(notes on building and measuring under hardware limits)*
- YouTube: [@banmadi-dev](https://www.youtube.com/@banmadi-dev) *(Korean technical videos on AI agents, verification, and local LLMs)*

## 1. Agent Runners & Workspace Safety

### [stewart](https://github.com/midopa-dept/stewart)
**A small agent runner that lets a model you host work on a local folder**

[![stewart hub: reproducing and fixing a checkout-total bug](https://github.com/midopa-dept/stewart/raw/main/docs/images/hero.en.png)](https://github.com/midopa-dept/stewart/blob/main/docs/demo.en.md)

- Connects to any OpenAI-compatible server (`llama.cpp`, `vLLM`) or the Anthropic Messages API.
- Runs in a browser hub (multiple conversations, branches, and workers) or the terminal (`stewart chat`).
- External-API hubs run as isolated named instances (separate settings, state, and memory) inside a macOS sandbox.
- Workdir bounds and approvals, memory and skills, and two-stage context compaction (mask old tool results, then summarize).
- With the same Claude model on 16 exploratory tasks, it used 0.69–0.77× the cost per run and 0.72–0.80× the time of Claude Code, with no meaningful difference in success rate (exploratory measurement, not a general claim).

[README](https://github.com/midopa-dept/stewart#readme) · [Demo screens](https://github.com/midopa-dept/stewart/blob/main/docs/demo.en.md) · [Research notes (Korean)](https://github.com/midopa-dept/stewart/blob/main/docs/research-notes.md)

- **[stewart-cloud](https://github.com/midopa-dept/stewart-cloud)** (`v0.2.1`): Serve an open model with vLLM on a rented GPU, reachable only over your own Tailscale network, and attach it to `stewart`.
- **[stewart-tune](https://github.com/midopa-dept/stewart-tune)**: Experimental pipeline for filtering, judging, and preparing agent run logs for post-training.
- **[cairn-harness](https://github.com/midopa-dept/cairn-harness)**: A small declarative contract for projects where LLM agents modify code over long periods (authority, task state, verification, evidence, recovery).
- **[agent-workspace-hardening](https://github.com/midopa-dept/agent-workspace-hardening)**: Managed settings and a `git-guard` hook that narrow what coding agents can reach on macOS, with test findings on where permission rules behaved unexpectedly.

### Built alongside `stewart` *(authorized environments only)*
For security research, defensive training, and education on systems you own or have explicit written permission to test. Use against any other target is prohibited.
- **[cassandra](https://github.com/midopa-dept/cassandra)**: Research tool using a small LLM (~27B) to scan authorized targets for web vulnerabilities and draft PoCs.
- **[nightjar](https://github.com/midopa-dept/nightjar)**: Windows 10 C2 practice environment for phishing-response training and defensive education.

## 2. Local LLM Inference, Verification & Post-Training

- **[mlx-lm-ossia](https://github.com/midopa-dept/mlx-lm-ossia)**: Community MIT fork of `ml-explore/mlx-lm` fixing post-training bugs (adapter persistence, long-pair prompt mismatch, non-finite GRPO reward guards) with offline unit tests.
- **[day-for-night](https://github.com/midopa-dept/day-for-night)**: Controlled local GPU inference accuracy measurements (KL divergence noise floor, greedy decoding reproducibility, speculative decoding vs. baseline) with reproducible harnesses and explicit limits.
- **[rotoscope-llm](https://github.com/midopa-dept/rotoscope-llm)**: Personal study notes and code tracing how LLMs work from fundamentals to frontier architectures.

## 3. Open AI & Security Education

- **[local-ai-textbook](https://github.com/midopa-dept/local-ai-textbook)** *(Korean, 161-page PDF, MIT)*: Air-gapped local LLM textbook and labs (including `LOCAL_CODING_AGENT_v2`) for security practitioners learning to verify AI output against source evidence on a standard PC.
- **[education-harness](https://github.com/midopa-dept/education-harness)** *(MIT)*: Rules and verification workflow for authoring technical textbooks and course packs with coding agents.
- **[ai-knowledge-atlas](https://github.com/midopa-dept/ai-knowledge-atlas)**: Knowledge graph for a non-linear Korean AI textbook (504 concepts, 817 learning objectives) with validators and a review-candidate first chapter.

## 4. Verifiable Legal AI & Law-Tech *(upcoming)*

- Developing reproducible verification harnesses for statutory reasoning, counterexample search, and solo oral-interview preparation; public repositories will be linked here after independent review.

## Current Focus

- Runner design for small/local models: compensating for model weaknesses with harness-side verification and isolation
- Reproducible evaluation: preregistered plans, baselines, side-by-side runs, and explicit limits
- Open technical education and transparent tooling without gatekeeping

*Public repositories under this account are transitioning to an English `README.md` with a linked Korean `README.ko.md` at the top (some course texts and detailed notes inside repositories are in Korean). The text of this profile page is licensed under CC BY 4.0; each linked repository carries its own license.*

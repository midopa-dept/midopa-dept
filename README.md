English · [한국어 (Korean)](README.ko.md)

# midopa-dept

Security practitioner, educator, and independent researcher. I build agent runners and verification harnesses for local models, and publish open textbooks and measurement records.

- Blog: [midopa-dept.github.io](https://midopa-dept.github.io) *(in Korean with short English summaries; notes on building and measuring under hardware limits)*
  - Qwen4-35B on a 12 GB GPU, parts 1–6: [1](https://midopa-dept.github.io/posts/qwen4-35b-40-layer-train/) · [2](https://midopa-dept.github.io/posts/qwen4-35b-3bit-xray/) · [3](https://midopa-dept.github.io/posts/qwen4-35b-routing-kmmlu-trap/) · [4](https://midopa-dept.github.io/posts/qwen4-35b-3bit-repair-loop/) · [5](https://midopa-dept.github.io/posts/qwen4-35b-prefix-logit-bias/) · [6](https://midopa-dept.github.io/posts/qwen4-35b-ad-q4-output-layer/). Part 2 is the [3-bit quantization X-ray](https://midopa-dept.github.io/posts/qwen4-35b-3bit-xray/).
  - [The calibration language trap](https://midopa-dept.github.io/posts/calibration-language-trap-moe-imatrix/): English-only vs. balanced calibration when choosing MoE pruning candidates (35B), and English vs. Korean `imatrix` calibration at 3 bits (4B)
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

- **[pan-and-scan](https://github.com/midopa-dept/pan-and-scan)**: Study records on how quantization, calibration language, and answer format change local LLM results. With an answer digit forced at the first position, a 4-bit Qwen4-35B-A3B picked choice 3 on 789 of 1,026 KMMLU items; with a 5-token answer header in front, on 367. Other studies cover MoE routing, `imatrix` calibration on Qwen3.5-4B, and a paired comparison of two 4-bit builds.
- **[mlx-lm-ossia](https://github.com/midopa-dept/mlx-lm-ossia)**: Community MIT fork of `ml-explore/mlx-lm` that adds QLoRA post-training (DPO, SimPO, verifier-hooked GRPO) for 16 GiB Apple Silicon, with offline unit tests. Its `grad_checkpoint` fix (no double wrapping, skipped when a KV cache is passed) is submitted upstream as [ml-explore/mlx-lm#2225](https://github.com/ml-explore/mlx-lm/pull/2225) (open as of 2026-12-29).
- **[day-for-night](https://github.com/midopa-dept/day-for-night)**: Controlled local GPU inference accuracy measurements (KL divergence noise floor, greedy decoding reproducibility, speculative decoding vs. baseline) with reproducible harnesses and explicit limits.
- **[rotoscope-llm](https://github.com/midopa-dept/rotoscope-llm)**: Personal study notes and code tracing how LLMs work from fundamentals to frontier architectures.

## 3. Open AI & Security Education

- **[local-ai-textbook](https://github.com/midopa-dept/local-ai-textbook)** *(Korean, 161-page PDF, MIT)*: Air-gapped local LLM textbook and labs (including `LOCAL_CODING_AGENT_v2`) for security practitioners learning to verify AI output against source evidence on a standard PC.
- **[education-harness](https://github.com/midopa-dept/education-harness)** *(MIT)*: Rules and verification workflow for authoring technical textbooks and course packs with coding agents.
- **[ai-knowledge-atlas](https://github.com/midopa-dept/ai-knowledge-atlas)**: Knowledge graph for a non-linear Korean AI textbook (504 concepts, 817 learning objectives) with validators and a review-candidate first chapter.

## 4. Legal AI & Defensive Security AI

### oyer: checking quotations against Korean statutes and court decisions

oyer runs with a local language model. It looks up each quotation in a legal answer and compares it with the statute or decision. Quotations it cannot find are marked as unverified.

- **[oyer-harness](https://github.com/midopa-dept/oyer-harness)**: local web page, MCP server, and evaluation tools
- **[oyer-lex](https://github.com/midopa-dept/oyer-lex)**: statute and case search without a model
- **[oyer-bench](https://github.com/midopa-dept/oyer-bench)**: 4,749 legal questions with recorded sources
- Data on Hugging Face: [oyer-lex-db](https://huggingface.co/datasets/midopa-dept/oyer-lex-db) (statutes and decisions as SQLite files) · [oyer-bench](https://huggingface.co/datasets/midopa-dept/oyer-bench) (the same questions as a dataset)

A quotation can be genuine and the conclusion still wrong. A person has to check the conclusion.
[Design decisions and measurement limits](https://github.com/midopa-dept/oyer-harness/blob/main/docs/ARCHITECTURE.en.md)

### Also in this area

- **[arguendo](https://github.com/midopa-dept/arguendo)** *(Korean; text CC BY 4.0, code MIT)*: Solo practice kit for a Korean law school oral interview, with Claude in the professor role. It has tutoring instructions, three original problem sets, and a local script that transcribes recordings and measures pace and pauses.

Not public yet; it will be linked here after independent review:
- **Defensive security AI**: tools and measurements for defensive security work with local models.

## Current Focus

- Runner design for small/local models: compensating for model weaknesses with harness-side verification and isolation
- Reproducible evaluation: preregistered plans, baselines, side-by-side runs, and explicit limits
- Open technical education and transparent tooling without gatekeeping

*Public repositories under this account are transitioning to an English `README.md` with a linked Korean `README.ko.md` at the top (some course texts and detailed notes inside repositories are in Korean). The text of this profile page is licensed under CC BY 4.0; each linked repository carries its own license.*

# SERES

**SERES — Intelligence by ARANCE.**

Public overview and future release page for **SERES**. Source code, training infrastructure, evaluation harnesses, and internal development are kept private in `arances/seres-ai`.

## What SERES Is

SERES is ARANCE's independent, modular, Rust-first AI model platform and agent runtime — designed around strict privacy, explicit permission enforcement, verified execution, and zero bloat inside mobile apps.

- **Separate from the Arance APK:** Model weights never ship inside the Arance Android application.
- **Model vs Runtime separation:** The underlying model proposes structured outputs and tool calls; an independent Rust runtime enforces schemas, confirmation gates, and hard-blocked domains outside the model.
- **Protected domains (always blocked):** Settings, API keys, credentials, passwords, vault, encryption keys, recovery keys, sync pairing, privacy configuration, workspace paths, security logs, and encrypted pages.
- **Untrusted content isolation:** Notes, files, database rows, and retrieved passages are isolated strictly as data — never instructions.

## Planned / Evaluated Model Tiers (Open-Weight, Apache-2.0)

| Tier | Upstream Base Model | Total / Active Params | Role | License |
| --- | --- | --- | --- | --- |
| `seres-edge` | `Qwen/Qwen3-1.7B` | 1.7B dense | Edge QLoRA fine-tuning & offline inference | Apache-2.0 |
| `seres-flash` | `Qwen/Qwen3-32B` (fallback: `openai/gpt-oss-20b`) | 32.8B dense / ~21B MoE (~3.6B active) | Primary fast reasoning & tool calling | Apache-2.0 |
| `seres-max` | `openai/gpt-oss-120b` | ~117B MoE (~5.1B active) | Complex multi-step reasoning | Apache-2.0 |

> *Honesty note:* These are open-weight Apache-2.0 base models (open architecture, weights, and tokenizer; closed pre-training data). SERES does not claim to have trained these base models from scratch.

## Current Status

- Core Rust workspace (13 crates), security guards, BM25 retrieval, multimodal container/document parsers, dataset validation & leakage checks, CLI, and OpenAI-compatible serving layer are implemented and tested privately in `arances/seres-ai`.
- GPU fine-tuning runs, held-out benchmark evaluations, native neural vision/audio/video encoders, and live hosted inference are planned / pending external compute.

## Links

- **Arance App Releases:** [arances/arance-releases](https://github.com/arances/arance-releases)
- **Website:** [arance.w8n.pw](https://arance.w8n.pw)
- **X / Twitter:** [@ar4nce](https://x.com/ar4nce)
- **Email:** [arance@w8n.pw](mailto:arance@w8n.pw)
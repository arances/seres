# SERES

**SERES — Intelligence by ARANCE.**

Public overview and future release page for **SERES**. Source code, model implementation, training infrastructure, evaluation harnesses, and internal development are kept private in `arances/seres-ai`.

## What SERES Is

SERES is ARANCE's independent, modular, Rust-first AI model platform and agent runtime — built around strict privacy, explicit permission enforcement, verified execution, and zero bloat inside mobile apps.

- **Separate from the Arance APK:** Model weights never ship inside the Arance Android application.
- **Native SERES protocol (`/seres/v1/*`):** Typed versioned API (`GET /health`, `GET /seres/v1/models`, `GET /seres/v1/audit`, `POST /seres/v1/generate`) with `SeresNative` and `LlamaCpp` backend adapters (never fabricates mock responses).
- **Executable Rust model core:** Pure-Rust Decoder-Only Transformer (`RMSNorm`, `RoPE`, causal `GQA`, `SwiGLU`, incremental `KV cache`), exact analytical backpropagation + AdamW training loop, finite-difference gradient tests, nucleus sampling inference, and SHA-256-verified checkpoint/package formats (`seres-ckpt-v1`, `seres-pkg-v1`).
- **Model vs Runtime separation:** The model proposes structured outputs and tool calls; an independent Rust runtime enforces typed schemas across 69 real Arance actions, confirmation gates, and hard-blocked protected domains outside the model.
- **Protected domains (always blocked):** Settings, API keys, credentials, passwords, vault, encryption keys, recovery keys, sync pairing, privacy configuration, workspace paths, security logs, and encrypted pages.
- **Untrusted content isolation:** Notes, files, database rows, and retrieved passages are isolated strictly as data — never instructions.

## Planned / Evaluated Production Tiers (Open-Weight, Apache-2.0)

| Tier | Upstream Base Weight ID | Total / Active Params | Role | License |
| --- | --- | --- | --- | --- |
| `seres-edge` | `Qwen/Qwen3-1.7B` | 1.7B dense | Edge QLoRA fine-tuning & local serving | Apache-2.0 |
| `seres-flash` | `Qwen/Qwen3-32B` (fallback: `openai/gpt-oss-20b`) | 32.8B dense / ~21B MoE (~3.6B active) | Primary fast reasoning & tool calling | Apache-2.0 |
| `seres-max` | `openai/gpt-oss-120b` | ~117B MoE (~5.1B active) | Complex multi-step reasoning | Apache-2.0 |

> *Honesty note:* These are Apache-2.0 open-weight base models (open weights and tokenizer; closed pre-training data). SERES does not claim to have pretrained these base models from scratch. CPU CI trains only a tiny random-init verification Transformer (`seres-transformer-tiny-v1`) to verify math, convergence, checkpointing, and KV-cached inference.

## Current Status

- **19 Rust crates**, **44 passing tests**, `cargo clippy -D warnings`, `cargo fmt --check`, and `cargo audit` verified in GitHub Actions (`arances/seres-ai`).
- **Still external / pending GPU compute:** Fine-tuning `seres-edge` on a free Colab/Kaggle T4 GPU, live hosted inference benchmarks, and native neural vision/audio/video encoders (`seres-multimodal` currently performs deterministic parsing & header inspection only).

## Links

- **Arance App Releases:** [arances/arance-releases](https://github.com/arances/arance-releases)
- **Website:** [arance.w8n.pw](https://arance.w8n.pw)
- **X / Twitter:** [@ar4nce](https://x.com/ar4nce)
- **Email:** [arance@w8n.pw](mailto:arance@w8n.pw)

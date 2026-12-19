# Aurelius Wiki

Welcome to the **Aurelius** research and engineering wiki — an open-source platform and evidence-gated research program for hybrid linear-attention LLMs (**Gated DeltaNet / delta-rule + full attention**), post-training (**SFT → DPO → GRPO/RLVR**), verifier-native inference, and mechanistic interpretability.

> **Falsification First:** Every empirical claim cites its measured artifact. Published results include nulls, divergences, and falsifications alongside wins.

## Live Snapshot (`2026-12-18`)

- **Primary Campaign ([Aurelius Zero 4B A1B](Aurelius-Zero-4B-A1B))**: From-scratch `3:1` GDN:RoPE looped hybrid MoE (`3.457B` Stage-1 / `4.086B` Stage-2 after `23 → 28` upcycling, `~1.06B–1.09B` active/token).
  - **Stage-1 Complete**: Finished at step **`30,518`** (`2.000B` tokens; `eval_ckpt_final_030518.json`: `val_loss_p2 = 2.8329`, `val_ppl_p2 = 16.99`, `recall_d16 = 0.75`, `core_mean_cond = 38,331.02`, `core_mean_erank = 1,413.96`).
  - **Stage-2 Leg 1 LIVE (`PID 3012716`)**: Accelerated **`2.10×`** via checkpoint-safe `k1_to_k2` (`--train-loop-passes 1` Legs 1–4) + `aux_only_fast` (`mtp=0, aux_ce=0.10, self_kd=0`) + `act_ckpt_frac=0.70`. Past step **`505 / 15,259`** (`33.10M` tokens, **`2,130–2,612 tok/s`**, `72.663 GiB` peak, step-250 `val_loss = 2.2141`, step-500 `val_loss = 2.3436` / `k1=2.5032` / `k3=2.8102` at warmup end `lr_scale=1.0`).
  - **Stage-2 Legs 2–8 & Leg 5 Promotions**: `knapsack` activation checkpointing default (`+729.7 ms/mb` at `seq=4096`); `--gqa-log-scaling-alpha 0.0` (disabled after `-0.053` nat regression fix); Legs 5–8 promote gated `--pc-cbxhc` (`pass_idx < 2`) + `--relph-symploop` via `--allow-optin-graft`. Real-shard GDN `seq_len=2048/4096/8192` audit passed (`all_finite=true`, `peak_gib=1.371`).
  - **Hardware, Foundry & Theory**: Blackwell `sm_121` FP8 canary rejected standalone dynamic FP8 (`0.77–0.78×` FWD+BWD) while measuring raw `NVFP4 2.35×` (`150.2 TF/s`); `18/19` Kaggle foundry jobs harvested (`spinor_gdn` fixed & re-running on `acct2`); `6` frontier inventions + `7` morphed AI-lab equations verified on CPU.
  - **Stage-3 & Serving**: `train_stage3_rlvr.py` patched with non-negative Schulman `k3` KL (fixes negative-KL hacking bug); `serve_zero_spec.py` (`1.541×` CUDA BF16 speedup), `BatchedLoRAExperts` (`9.84 MB` at `r=1`), `AZR-Lite` (`5,000` verified episodes).
- **Public Model ([Aurelius 9B and Post Training](Aurelius-9B-and-Post-Training))**: [Aurelien33/Aurelius-9B](https://huggingface.co/Aurelien33/Aurelius-9B) (Qwen3.5-9B; `24` GDN + `8` full-attention layers, merged BF16, Apache-2.0, observed-loss screen).

## Wiki Contents

| Page | Description |
|---|---|
| [Timeline and History](Timeline-and-History) | Complete chronological history from Cycle 139 (`2026-04-18`) through `2026-12-15` |
| [Platform Architecture](Platform-Architecture) | Full-stack layout (Python, Rust, Node BFF, React 19), APIs, security hardening, CI gates |
| [Aurelius 9B and Post Training](Aurelius-9B-and-Post-Training) | Public 9B release, E1–E10 recall fix, Distillation v3 (`+0.77 pp`), P3 RLVR (`+4.77 pp`), `AUR-VER-02` |
| [Aurelius Zero 4B A1B](Aurelius-Zero-4B-A1B) | Locked architecture, Stage-1 learning curve (Legs 1A–1F), Stage-2 v3 shards, `ckpt_022000` eval |
| [Frontier Equations and Innovations](Frontier-Equations-and-Innovations) | Tier 0/1 equations, Thinking Machines Lab Wave-1, Wizard Inventions, `BatchedLoRAExperts`, Adaptive $\gamma^*$ |
| [Intellectual Ability and Pretraining Science](Intellectual-Ability-and-Pretraining-Science) | Maximizing reasoning across Pretraining, Mid-Training (`v4_hq`), Stage-3, and exact `32K->128K` tokenizer math |
| [Research Results and Falsifications](Research-Results-and-Falsifications) | SISA, AMC Claims Ledger, systems/precision audits, 112B ValueReadout, `TRACE_PLAN`, Kaggle pilots |
| [Quick Start and Operations](Quick-Start-and-Operations) | Bootstrap, serving, `make ci`, training runbook, CPU-only tests, cloud offload, wiki sync |

## Key Links

- **GitHub Repository**: [Aurelien033/Aurelius](https://github.com/Aurelien033/Aurelius)
- **Public Model**: [Aurelien33/Aurelius-9B](https://huggingface.co/Aurelien33/Aurelius-9B)
- **Changelog**: [CHANGELOG.md](https://github.com/Aurelien033/Aurelius/blob/main/CHANGELOG.md)

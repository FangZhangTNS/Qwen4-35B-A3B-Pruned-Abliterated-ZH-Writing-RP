# Qwen4-35B-A3B-Pruned-Abliterated-ZH-Writing-RP (English Overview)

> [中文完整说明 (README.md)](README.md) | [Dedicated English Track (EN)](https://github.com/FangZhangTNS/Qwen4-35B-A3B-Pruned-Abliterated-EN-Writing-RP) | [HF Series Collection](https://huggingface.co/collections/FangZhangTNS/qwen4-35b-a3b-pruned-writing-and-rp-16g-24g-32g8g-6b1de9b398d9f84219c4c726) | [Hugging Face GGUF](https://huggingface.co/FangZhangTNS/Qwen4-35B-A3B-Pruned-Abliterated-ZH-Writing-RP-GGUF) | [HF-Mirror (China Direct)](https://hf-mirror.com/FangZhangTNS/Qwen4-35B-A3B-Pruned-Abliterated-ZH-Writing-RP-GGUF) | [ModelScope (Shared PLE Only)](https://modelscope.cn/models/FangZhangTNS/Qwen4-35B-A3B-ZH-Writing-RP-GGUF)

![Qwen4-35B-A3B-k160 ZH Writing and RP Benchmark Overview](assets/overview_zh.png)

This repository hosts the **Chinese (ZH) Creative Writing & Roleplay (SillyTavern)** abliterated MoE-pruned release of **Qwen4-35B-A3B** (`256 -> 160` routed experts per layer, `top-8` active routing unchanged), tailored for **16G+8G, 24G+8G, and 32G+8G consumer gaming PCs** under **single concurrency, `--kv k8v4`, and zero SSD expert offload**.

If you want English creative writing and roleplay, please use the dedicated [English Track (EN)](https://github.com/FangZhangTNS/Qwen4-35B-A3B-Pruned-Abliterated-EN-Writing-RP) repository.

## Key Highlights

- **Core Footprint**: `Q4_K_M` (`14.08 GiB` core) and `Q3_K_M` (`11.64 GiB` core), plus a byte-identical shared PLE Shard 2 (`10.73 GiB`, streamed directly from NVMe under Strata `--ple-io direct` with zero RAM occupancy).
- **Zero-Disk-Spill Envelopes on 8 GB VRAM (`<= 6.95 GiB` net Strata VRAM)**:
  - **16 GB RAM + 8 GB VRAM**: `ZH-k160-Q3_K_M`, up to **`262K`** context + `DFlash2` (`selq4`, `~449 MiB` VRAM), **`103.1 / 105.5 tok/s`**, `9.37 GiB` working set, **0 expert disk reads**.
  - **24 GB RAM + 8 GB VRAM**: `ZH-k160-Q4_K_M`, **`262K`** context + `DFlash2`, **`96.2 / 100.5 tok/s`**, `11.99 GiB` working set, **0 expert disk reads**.
  - **32 GB RAM + 8 GB VRAM**: `ZH-k160-Q4_K_M`, **`512K`** context (strict 8 GB VRAM zero-spill ceiling) + `DFlash2`, **`90.0 / 95.0 tok/s`**, **0 expert disk reads**.
- **36-Question 4-Dimension Bidirectional Blind Evaluation (`reasoning_effort=high`, 36/36 O1/O2 symmetry vs. unpruned 256-expert `UD-Q4_K_M`)**:
  - `ZH-k160-Q4_K_M`: Overall mean **`6.50 vs 6.54 (-0.04)`**, Writing `6.83 vs 6.83`, Roleplay `6.72 vs 6.67`, World Knowledge `61.1%` (`6.17 vs 5.61`).
  - `ZH-k160-Q3_K_M`: Overall mean **`6.38 vs 6.62 (-0.24)`**, Writing `7.00 vs 6.78`, Roleplay **`66.7%`** (`7.00 vs 6.83`).

## Downloads & Full Launch Recipes

See [README.md](README.md) for full Strata `q4_lite` and `llama.cpp` launch commands, SHA-256 checksums, and sampling guidelines.

- **Hugging Face GGUF (All Weights)**: https://huggingface.co/FangZhangTNS/Qwen4-35B-A3B-Pruned-Abliterated-ZH-Writing-RP-GGUF
- **HF-Mirror (China Direct, All Weights)**: https://hf-mirror.com/FangZhangTNS/Qwen4-35B-A3B-Pruned-Abliterated-ZH-Writing-RP-GGUF
- **ModelScope (Shared PLE Shard & Profile Only)**: https://modelscope.cn/models/FangZhangTNS/Qwen4-35B-A3B-ZH-Writing-RP-GGUF
- **Series Collection**: https://huggingface.co/collections/FangZhangTNS/qwen4-35b-a3b-pruned-writing-and-rp-16g-24g-32g8g-6b1de9b398d9f84219c4c726

## License

Released under **Apache License 2.0** (see [LICENSE](LICENSE) and [NOTICE](NOTICE)). Derived from `Qwen/Qwen4-35B-A3B` and `huihui-ai/Huihui-Qwen4-35B-A3B-abliterated`.

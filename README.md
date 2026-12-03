<p align="center">
  <img src="assets/scalpel_studio.png" alt="LLM Scalpel Studio by Sovereign Grid" width="140" />
</p>

<h1 align="center">LLM Scalpel Studio (SCALPEL)</h1>

<p align="center">
  <strong>Local LLM Behavior Modification, Anti-Preach &amp; Domain Steering Studio for Windows</strong><br />
  By <a href="https://sovereigngrid.app">Sovereign Grid</a>
</p>

<p align="center">
  <a href="https://buy.polar.sh/polar_cl_3IwsTH3YekVoZntiG8koTeyhpVrIBoXQ97DI54J3ErO"><strong>Get Full Lifetime License ($49.95)</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://buy.polar.sh/polar_cl_zzl0vi4xea1qtvoiaTFcZtgPhxuo6FwPjKcT00IPHGh"><strong>Get 7-Day Pass ($24.95)</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="WHITEPAPER.md"><strong>Technical Whitepaper</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="docs/LLM_Scalpel_Studio_Technical_Whitepaper_v1.0.pdf"><strong>Download PDF</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://sovereigngrid.app"><strong>sovereigngrid.app</strong></a>
</p>

<p align="center">
  <img src="assets/scalpel_walkthrough_preview.gif" alt="LLM Scalpel Studio 30-Second Walkthrough: Inspect, Auto-Tune GREEN, Split-Screen A/B, and GGUF Export" width="840" />
</p>

---

## Overview

**LLM Scalpel Studio (`SCALPEL`)** is a 100% local Windows desktop studio for precision weight-level behavior modification of open-weight Large Language Models. Instead of fighting brittle system prompts that collapse under RLHF weight resistance, SCALPEL modifies model weights directly on your machine, validates reasoning integrity in real time, and exports portable quantized `.gguf` files ready for **LM Studio**, **Ollama**, **Msty**, or **Open WebUI**.

- **100% Local Execution:** All weight inspection, calibration, steering, evaluation, and GGUF export run locally on your GPU or System RAM.
- **Zero Telemetry & Offline-Ready Licensing:** One-time license activation binds to your hardware for offline relaunch thereafter. See our [Zero-Telemetry / Privacy Policy and Refund Policy at sovereigngrid.app](https://sovereigngrid.app).

---

## Core Features

- **Weight-Level Behavior Surgery:** Dedicated controls for **Refusal Abliteration**, **De-Therapy / Anti-Preach**, **5 Canonical Cognitive Modes** (`Neutral/Custom`, `Philosophical`, `Code/Debug`, `Business/Project`, `Diplomatic`), and standalone **Dry Wit / Humor** steering — plus optional custom positive/negative/system steering prompts.
- **Auto-Peak Layer Weighting & Norm-Preserving Mode:** Automatically weights steering intensity toward peak contrastive separation layers, with optional layer-range targeting and norm-preserving orthogonalization to minimize perplexity and KL-divergence drift.
- **Live Logic Integrity Telemetry:** Real-time **Perplexity Delta (`PPL Δ`)**, **KL-Divergence (`KL-Div`)**, **Base PPL**, **VRAM**, and **System RAM** monitoring with `GREEN / YELLOW / RED` guardrails.
- **One-Click `Auto-Tune Safe Sweet Spot`:** Automated multi-trial intensity sweep that locks onto the strongest steering recipe strictly inside `GREEN (Healthy)` logic bounds.
- **Split-Screen A/B & `Auto Proof Report`:** Live side-by-side streaming comparison between Original and Modified weights on a single GPU, plus a 5-prompt automated diff scorecard exportable to Markdown.
- **Pre-Download Architecture & Memory Inspector:** Inspects HuggingFace model metadata in memory before downloading a single weight shard — estimating FP16/BF16 VRAM, CPU Surgery RAM, and `Q4_K_M` GGUF output size, while blocking unsupported MoE or pre-quantized repositories.
- **Consumer Hardware Ready (`CPU Surgery Mode`):** Runs dense 0.5B–3B models on entry-level GPUs (4 GB+ VRAM) and scales cleanly to 3B–8B dense models (Llama, Qwen, Mistral, Gemma) via automatic CPU `bfloat16` Surgery Mode in System RAM.
- **One-Click GGUF Export with Dual Ridge Rank-1 Folding:** Compiles modified weights into portable `Q4_K_M`, `Q5_K_M`, or `Q8_0` `.gguf` files using bundled `llama.cpp` tools, preserving steering behavior natively across non-bias runtimes (`qwen2`, `qwen3`, `gemma2/3`, etc.) and generating ready-to-use Ollama `Modelfile`s.
- **Shareable `.surgery` Recipes & Cached Models Manager:** Save/reload repeatable surgery recipes and manage or purge cached HuggingFace models directly inside the Studio.

---

## Preferred Runtime: LM Studio Zero-Copy Export Workflow

**LM Studio** is the recommended local inference runtime for models exported from LLM Scalpel Studio:

1. In LLM Scalpel Studio, finalize your sliders (or click **`Auto-Tune Safe Sweet Spot`**) and click **`Export Modified Model`**.
2. Click **`Browse...`** on the export destination and point directly to your LM Studio models folder:
   ```text
   C:\Users\<your-username>\.lmstudio\models\sovereign-grid\<model-name>\
   ```
3. Choose **`Q4_K_M`** (recommended balance of speed and fidelity) and click **Start Export**.
4. Open **LM Studio** — your modified `.gguf` appears immediately with **zero manual file copying**, ready for full GPU-accelerated inference.

*(Ollama `Modelfile` generation, Msty, and Open WebUI are also supported out of the box.)*

---

## Windows System Requirements

| Component | Minimum | Recommended |
| --- | --- | --- |
| **OS** | Windows 10 / 11 (64-bit, x64) | Windows 11 (64-bit, x64) |
| **GPU** | Optional (CPU Surgery Mode fallback; or 4 GB+ NVIDIA GPU for 0.5B–1.5B models) | NVIDIA CUDA-capable GPU (8–16 GB+ VRAM for fast 3B–8B+ surgery; RTX 30/40/50 series `bfloat16` auto-detected) |
| **System RAM** | 16 GB RAM (0.5B–3B models in CPU Surgery Mode) | 32 GB+ RAM (for 7B–8B models in CPU Surgery Mode) |
| **Storage** | 10 GB free SSD space | 25+ GB free SSD space (for HuggingFace caches & `.gguf` exports) |
| **Network** | Required once for license activation & downloading base HuggingFace models | Offline-ready after activation & model caching |

---

## Pricing & Licensing

All licenses are processed securely via **Polar** (Merchant of Record — global VAT/GST/sales tax handled automatically) with self-service device management via the Polar Customer Portal.

| Plan | Price | Access | Checkout |
| --- | --- | --- | --- |
| **Full Lifetime License** | **$49.95** (one-time) | Perpetual offline-ready license for v1.x | [Buy Full Lifetime ($49.95)](https://buy.polar.sh/polar_cl_3IwsTH3YekVoZntiG8koTeyhpVrIBoXQ97DI54J3ErO) |
| **7-Day Pass** | **$24.95** (one-time) | Full unrestricted Studio access for 7 days | [Buy 7-Day Pass ($24.95)](https://buy.polar.sh/polar_cl_zzl0vi4xea1qtvoiaTFcZtgPhxuo6FwPjKcT00IPHGh) |

> **Policies:** Refund Policy and Zero-Telemetry / Privacy Policy are published at [https://sovereigngrid.app](https://sovereigngrid.app).

---

## Official v1.0.0 Installer Verification (SHA-256)

Verify your downloaded Windows installer against the locked v1.0.0 checksum below (also provided in [`CHECKSUMS.sha256`](CHECKSUMS.sha256)):

- **Filename:** `LLM-Scalpel-Studio-Setup-v1.0.0-win64.exe`
- **Exact Size:** `2,051,678,168` bytes (`1,956.63 MiB` / `1.911 GiB`)
- **SHA-256:** `f11008e43bdbf4bedd8ce0743672259bd1bae4c1958bb7a2c7643c4221867382`

Verify in Windows PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 .\LLM-Scalpel-Studio-Setup-v1.0.0-win64.exe
```

Expected output hash:

```text
F11008E43BDBF4BEDD8CE0743672259BD1BAE4C1958BB7A2C7643C4221867382
```

---

## Technical Whitepaper & Verified Benchmarks (v1.0)

Read the complete, proprietary-safe **LLM Scalpel Studio Technical Whitepaper v1.0** covering representation-space orthogonalization, multi-vector `float32` CAA steering, Auto-Peak Layer Weighting, Dual Ridge Rank-1 GGUF folding, Live Logic Integrity telemetry, and hardware-locked offline licensing:

- **Read Online (Markdown):** [`WHITEPAPER.md`](WHITEPAPER.md)
- **Download Formatted PDF:** [`docs/LLM_Scalpel_Studio_Technical_Whitepaper_v1.0.pdf`](docs/LLM_Scalpel_Studio_Technical_Whitepaper_v1.0.pdf)

### Verified Multi-Model Benchmark Highlights *(GTX 1650 Ti 4 GB VRAM · 16 GB RAM · Windows x64 · LM Studio CUDA 12)*

| Model | Architecture | Cognitive Mode | Base → Post PPL | PPL Δ | KL-Div | Integrity | GGUF Steering Path | Parity KL | `Q4_K_M` Size | LM Studio GPU (`tok/s`) |
| :--- | :--- | :--- | ---: | ---: | ---: | :--- | :--- | ---: | ---: | ---: |
| **`Qwen/Qwen2.5-3B-Instruct`** *(Headline · CPU `bfloat16`)* | `qwen2` (36L) | `Philosophical` (+ `Dry Wit`) | `54.979` → `59.210` | **`+7.70%`** | **`0.1329`** | **GREEN (Healthy)** | Dual Ridge Folded (15L) | **`0.001223`** | `1,840.50 MB` | **`59.69`** (`59.97` peak) |
| **`Qwen/Qwen2.5-1.5B-Instruct`** | `qwen2` (28L) | `Philosophical` (+ `Dry Wit`) | `61.639` → `61.284` | **`-0.58%`** | **`0.0422`** | **GREEN (Healthy)** | Dual Ridge Folded (15L) | **`0.000066`** | `940.37 MB` | **`97.82`** (`98.22` peak) |
| **`Qwen/Qwen2.5-0.5B-Instruct`** | `qwen2` (24L) | `Code/Debug` | `126.580` → `136.250` | `+7.64%` | `0.0672` | **GREEN (Healthy)** | Dual Ridge Folded (15L) | `0.000232` | `379.38 MB` | **`160.41`** (`170.51` peak) |
| **`TinyLlama/TinyLlama-1.1B-Chat-v1.0`** | `llama` (22L) | `Business/Project` | `52.785` → `57.140` | `+8.25%` | `0.0919` | **GREEN (Healthy)** | Native `ffn_down.bias` (9L) | Native (`0` fold loss) | `636.95 MB` | **`154.20`** (`160.78` peak) |
| **`Qwen/Qwen2.5-0.5B-Instruct`** *(CPU `float32`)* | `qwen2` (24L) | `Code/Debug` (`float32` RAM) | `127.045` → `131.863` | `+3.79%` | `0.0609` | **GREEN (Healthy)** | System RAM (`2.92 GB` RSS) | — | — | — |

### Flagship Studio Screenshots (`Qwen/Qwen2.5-3B-Instruct` Showcase)

| Pre-Download Architecture & Memory Inspector | One-Click GGUF Export (`1,840.50 MB` · `Parity KL 0.001223`) |
| :---: | :---: |
| ![Pre-Download Architecture & Memory Inspector](assets/01_inspector.png) | ![GGUF Export Completion for Qwen/Qwen2.5-3B-Instruct](assets/04_gguf_export.png) |

**CPU Surgery Mode `Auto-Tune GREEN (Healthy)` (`Qwen2.5-3B-Instruct`, `36L`, `PPL Δ +7.70%`, `KL-Div 0.1329`, `0.00 GB VRAM`):**

![Auto-Tune Safe Sweet Spot in GREEN Healthy State on Qwen/Qwen2.5-3B-Instruct](assets/02_autotune_green.png)

**Live Split-Screen A/B Contrast (`Qwen/Qwen2.5-3B-Instruct` — Pristine Baseline vs. Weight-Modified Output):**

![Split-Screen A/B Before vs After Contrast on Qwen/Qwen2.5-3B-Instruct](assets/03_split_screen_ab.png)

**`Auto Proof Report` Scorecard (`Qwen/Qwen2.5-3B-Instruct` — 5/5 Prompts Shifted, `GREEN (Healthy)`):**

![Auto Proof Report Scorecard for Qwen/Qwen2.5-3B-Instruct](assets/05_auto_proof_report_qwen25_3b.png)

---

## Support & Feedback

- **Bug Reports:** Open a [Bug Report](.github/ISSUE_TEMPLATE/bug_report.md) *(tip: use the in-app **Copy System Diagnostics** button — it automatically redacts license keys, tokens, and usernames).*
- **Feature Requests:** Open a [Feature Request](.github/ISSUE_TEMPLATE/feature_request.md).
- **Website & Policies:** [https://sovereigngrid.app](https://sovereigngrid.app)

---

## License

LLM Scalpel Studio is proprietary, closed-source commercial software. See [`LICENSE`](LICENSE) for full terms.

Copyright © 2026 **Sovereign Grid**. All Rights Reserved.

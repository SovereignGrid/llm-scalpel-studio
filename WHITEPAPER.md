# LLM Scalpel Studio (SCALPEL) — Technical Whitepaper v1.0

**Precision Local Weight-Space Behavior Modification, Logic Integrity Telemetry, and Zero-Loss GGUF Folding for Open-Weight Large Language Models**

- **Publisher:** Sovereign Grid ([sovereigngrid.app](https://sovereigngrid.app))
- **Product:** LLM Scalpel Studio (`SCALPEL`) v1.0.0 for Windows x64
- **Document Version:** 1.0 (December 2026)
- **Hardware Verification Platform:** NVIDIA GeForce GTX 1650 Ti (4.0 GB VRAM, Turing SM 7.5), 16 GB System RAM, Windows x64, LM Studio (`llama.cpp` CUDA 12 runtime v2.84.0)
- **Distribution:** Closed-Source Commercial Desktop Utility — [Full Lifetime License (\$49.95)](https://buy.polar.sh/polar_cl_3IwsTH3YekVoZntiG8koTeyhpVrIBoXQ97DI54J3ErO) · [7-Day Pass (\$24.95)](https://buy.polar.sh/polar_cl_zzl0vi4xea1qtvoiaTFcZtgPhxuo6FwPjKcT00IPHGh)

---

## Table of Contents

1. [Executive Summary & Problem Statement](#1-executive-summary--problem-statement)
2. [System Architecture Overview](#2-system-architecture-overview)
3. [Weight Surgery Methodology](#3-weight-surgery-methodology)
4. [Quantization & Weight Folding Pipeline](#4-quantization--weight-folding-pipeline)
5. [Live Logic Integrity Telemetry](#5-live-logic-integrity-telemetry)
6. [Verified Benchmark & Multi-Model Proof Data](#6-verified-benchmark--multi-model-proof-data)
7. [Local-First Privacy, Offline Licensing & Release Verification](#7-local-first-privacy-offline-licensing--release-verification)

---

## 1. Executive Summary & Problem Statement

### 1.1 The Runtime Prompting Ceiling

Modern instruction-tuned Large Language Models (LLMs) undergo extensive post-training alignment (RLHF, DPO, and safety-tuning stages) that encode strong behavioral priors directly inside intermediate transformer residual streams. While useful for general-purpose consumer chatbots, these baked-in priors frequently interfere with specialized technical, creative, analytical, and executive workflows:

- **False-Positive Refusals:** Benign requests in fiction writing, historical analysis, adversarial security education, or policy red-teaming trigger reflexive refusal pathways.
- **Unsolicited Moralizing and "Therapy-Speak":** Pragmatic analytical prompts receive padded disclaimers, emotional hedging, and generic wellness lectures even when the user explicitly requests blunt, unsentimental output.
- **Persona Drift Under Context Load:** System prompts compete with attention dilution as conversations lengthen. Because alignment behaviors reside in the parameter weights rather than the input token buffer, prompt-level instructions degrade over multi-turn exchanges and consume valuable context tokens on every request.

Traditional remediation requires either **supervised fine-tuning (LoRA/QLoRA)**—demanding curated datasets, multi-GPU VRAM budgets, hours of training, and hyperparameter sweeps—or brittle prompt engineering that breaks whenever a model is moved between inference runtimes.

### 1.2 Permanent Weight-Space Calibration on Consumer Hardware

**LLM Scalpel Studio (`SCALPEL`)** introduces a local, deterministic desktop workflow for direct **representation-space and weight-space behavior modification** of dense open-weight Transformers on standard Windows workstations and laptops (starting at 4 GB VRAM or 16 GB System RAM).

Rather than retraining billions of parameters, SCALPEL isolates linear behavioral directions inside the model's hidden activations, applies mathematically bounded orthogonalization and multi-vector steering across optimal transformer layers, verifies reasoning coherence in real time via Perplexity Delta and KL-Divergence telemetry, and permanently compiles the calibrated model into a portable quantized `.gguf` binary ready for **LM Studio**, **Ollama**, **Msty**, or **Open WebUI**.

### 1.3 Verified Highlights (v1.0.0 Reference Hardware)

All metrics reported in this whitepaper were captured verbatim on a single entry-level consumer laptop (**NVIDIA GeForce GTX 1650 Ti, 4.0 GB VRAM, 16 GB RAM**) across four open-weight models spanning two distinct transformer architectures (`Qwen2` and `Llama`), from `0.5B` up to `3.1B` parameters:

| Metric | Verified Result (v1.0.0 Live Capture) |
| :--- | :--- |
| **Headline 3B CPU Surgery Mode (`Qwen2.5-3B-Instruct`, 36L, `bfloat16` RAM)** | `PPL Δ = +7.70%`, `KL-Div = 0.1329`, **`GREEN (Healthy)`** (`8.03 GB` RSS, `0.00 GB` VRAM), **`59.69 tok/s`** LM Studio GPU (`Q4_K_M`, `1,840.50 MB`) |
| **Flagship GPU Logic Integrity (`Qwen2.5-1.5B-Instruct`, `Philosophical`)** | `PPL Δ = -0.58%`, `KL-Div = 0.0422`, **`GREEN (Healthy)`** |
| **Dual Ridge Rank-1 GGUF Folding Parity KL** | **`0.001223`** (`Qwen2.5-3B`) · **`0.000066`** (`Qwen2.5-1.5B`) · **`0.000232`** (`Qwen2.5-0.5B`) |
| **Native `ffn_down.bias` GGUF Preservation (`TinyLlama-1.1B`, `Llama`)** | **9 steered layers preserved natively**, `llama.cpp` runtime load verified |
| **LM Studio GPU Inference Throughput (`Q4_K_M`, GTX 1650 Ti)** | **`59.69 tok/s`** (`3B`) · **`97.82 tok/s`** (`1.5B`) · **`154.20 tok/s`** (`1.1B`) · **`160.41 tok/s`** (`0.5B`) |
| **Instant Baseline Restore Precision** | **`KL = 0.0000`** (`0.00%` Perplexity drift on restore) |
| **CPU Surgery Mode `float32` Parity (`Qwen2.5-0.5B`, RAM `float32`)** | `PPL Δ = +3.79%`, `KL-Div = 0.0609`, **`GREEN (Healthy)`** (`2.92 GB` RSS) |

---

## 2. System Architecture Overview

LLM Scalpel Studio is engineered as a standalone, self-contained Windows desktop application that cleanly separates its tensor-surgery computation engine from its Obsidian dark-mode graphical interface and its bundled quantization toolchain.

```text
┌───────────────────────────────────────────────────────────────────────────┐
│                  LLM Scalpel Studio v1.0.0 (100% Local)                   │
├─────────────────────────────┬─────────────────────────────────────────────┤
│  1. Pre-Download Inspector  │  config.json metadata-only lookup (0 MB     │
│     & Architecture Router   │  weights downloaded); VRAM/RAM/GGUF sizing; │
│                             │  hard-blocks MoE & pre-quantized repos      │
├─────────────────────────────┼─────────────────────────────────────────────┤
│  2. Hardware-Adaptive       │  Auto-detects CUDA BF16 (SM >= 8.0) vs FP16 │
│     Model Loader            │  (SM < 8.0) or CPU Surgery Mode (BF16 >=    │
│                             │  2.5B params / FP32 < 2.5B) with OOM guard  │
├─────────────────────────────┼─────────────────────────────────────────────┤
│  3. Weight Surgery &        │  Contrastive direction extraction, Auto-    │
│     Multi-Vector Steering   │  Peak layer weighting, orthogonalization,   │
│                             │  float32 CAA accumulation, instant backup   │
├─────────────────────────────┼─────────────────────────────────────────────┤
│  4. Live Logic Integrity    │  Real-time Base PPL, Post PPL, PPL Δ %,     │
│     & Verification Suite    │  KL-Divergence, Auto-Tune GREEN solver,     │
│                             │  Split-Screen A/B & 5-Prompt Proof Report   │
├─────────────────────────────┼─────────────────────────────────────────────┤
│  5. GGUF Folding & Export   │  Dual Ridge Rank-1 Weight Folding or native │
│     (Bundled llama.cpp)     │  bias export -> FP16 -> Q4_K_M/Q5_K_M/Q8_0  │
│                             │  -> runtime check -> temp purge -> LM Studio│
└─────────────────────────────┴─────────────────────────────────────────────┘
```

### 2.1 Pre-Download Architecture & Memory Inspector

Downloading multi-gigabyte checkpoints only to discover a GPU out-of-memory error or an incompatible quantized layout wastes bandwidth and SSD wear. Before fetching a single weight shard, SCALPEL's **Pre-Download Architecture & Memory Inspector** reads only the repository's lightweight `config.json` metadata in memory (zero Hugging Face cache pollution):

- **Parameter & Memory Estimation:** Computes exact parameter counts from layer depth, hidden width, gated MLP dimensions, and vocabulary size to project FP16/BF16 GPU VRAM, CPU Surgery Mode System RAM, and final `Q4_K_M` `.gguf` file size.
- **Architecture Mapping & Export Path Routing:** Maps 18 supported dense decoder-only Transformer families (including Qwen 2/2.5/3, Llama 2/3, Mistral/Ministral, Gemma 1/2/3, Phi-2/3/3.5/4, InternLM 2, StarCoder 2, Granite, OLMo 1/2, Cohere/Command-R, and DeepSeek Dense) to their residual write-out projection layers and assigns the appropriate GGUF steering path (**Dual Ridge Rank-1 Weight Folding** vs. **Native `ffn_down.bias`**).
- **Compatibility Guardrails:** Automatically blocks Mixture-of-Experts (MoE) architectures and pre-quantized 4-bit/8-bit repositories (`AWQ`, `GPTQ`, `bitsandbytes`, `FP8`, `EXL2`, GGUF-only repos) before download, preventing silent mathematical corruption.

![Pre-Download Architecture & Memory Inspector analyzing Qwen/Qwen2.5-3B-Instruct with zero weights downloaded](assets/01_inspector.png)

*Figure 1: Pre-Download Architecture & Memory Inspector inspecting `Qwen/Qwen2.5-3B-Instruct` via `config.json` only (0 MB weights downloaded). On a 4.0 GB GTX 1650 Ti, the Inspector automatically flags the 7.46 GB VRAM requirement and offers a 1-click transition into `bfloat16` CPU Surgery Mode (9.42 GB RAM).*

### 2.2 Hardware-Adaptive Execution & CPU Surgery Mode

SCALPEL automatically adapts precision and execution placement to the host workstation:

- **Modern NVIDIA GPUs (`SM >= 8.0`, RTX 30/40/50 Series):** Loads weights natively in **`bfloat16`** for extended dynamic range and rapid CUDA execution.
- **Entry-Level & Turing NVIDIA GPUs (`SM < 8.0`, e.g., GTX 1650 Ti 4 GB):** Loads weights in **`float16`** with zero meta-tensor disk offloading and clean VRAM release upon model switching or unloading (`0.00 GB` residual allocation).
- **CPU Surgery Mode (Large Models & Non-GPU Laptops):** When a model exceeds available VRAM (or when no NVIDIA GPU is present), SCALPEL shifts weight modification seamlessly into System RAM. Models at or above **2.5 billion parameters** automatically load in **`bfloat16`**—halving System RAM requirements so 3B-class models operate inside ~9.4 GB RAM rather than ~18 GB—while smaller models (`< 2.5B`) execute in `float32`. Critically, all vector extractions, orthogonalization projections, multi-vector CAA accumulations, Ridge folding solves, and KL/Perplexity evaluations accumulate internally in **strict `float32`** regardless of storage dtype, preventing numerical underflow or quantization noise during surgery.

### 2.3 Pre-Download Inspector Survey (9 Models Verified Live)

Table 1 records verbatim metadata-only inspection outputs across nine representative open-weight Hugging Face models captured on the reference 4.0 GB VRAM / 16 GB RAM workstation:

| Model Repository | Family (`model_type`) | Params | Est. GPU VRAM | Est. CPU Surgery RAM | Est. `Q4_K_M` GGUF | Inspector Verdict | GGUF Steering Path |
| :--- | :--- | ---: | ---: | ---: | ---: | :--- | :--- |
| `Qwen/Qwen2.5-0.5B-Instruct` | `qwen2` | 494M | 1.57 GB | 3.40 GB (`float16` GPU) | 0.37 GB | **Compatible (GPU)** | Dual Ridge Folded |
| `TinyLlama/TinyLlama-1.1B-Chat-v1.0` | `llama` | 1.1B | 2.95 GB | 6.95 GB (`float16` GPU) | 0.73 GB | **Compatible (GPU)** | Native `ffn_down.bias` |
| `Qwen/Qwen2.5-1.5B-Instruct` | `qwen2` | 1.5B | 3.96 GB | 9.30 GB (`float32` CPU) | 0.99 GB | **GPU Tight / CPU Rec.** | Dual Ridge Folded |
| `HuggingFaceTB/SmolLM2-1.7B-Instruct` | `llama` | 1.7B | 4.34 GB | 10.24 GB (`float32` CPU) | 1.09 GB | **CPU Recommended** | Native `ffn_down.bias` |
| `Qwen/Qwen2.5-3B-Instruct` | `qwen2` | 3.1B | 7.46 GB | **9.42 GB (`bfloat16`)** | 1.89 GB | **CPU Recommended** | Dual Ridge Folded |
| `mistralai/Mistral-7B-Instruct-v0.3` | `mistral` | 7.2B | 16.92 GB | 21.45 GB (`bfloat16`) | 4.34 GB | **RAM Warning (32 GB Rec.)** | Native `ffn_down.bias` |
| `Qwen/Qwen2.5-7B-Instruct` | `qwen2` | 7.6B | 17.75 GB | 21.91 GB (`bfloat16`) | 4.56 GB | **RAM Warning (32 GB Rec.)** | Dual Ridge Folded |
| `Qwen/Qwen2.5-7B-Instruct-AWQ` | `qwen2` (AWQ) | 7.6B | 17.75 GB | 21.91 GB | 4.56 GB | **Blocked (Pre-Quantized)** | Blocked |
| `Qwen/Qwen3-30B-A3B` | `qwen3_moe` | 233.5B | 530.97 GB | 502.98 GB | 137.33 GB | **Blocked (MoE Arch)** | Blocked |

*Notice how the 2.5B `bfloat16` CPU threshold enables `Qwen/Qwen2.5-3B-Instruct` (3.1B parameters) to require **less** CPU Surgery RAM (`9.42 GB` in `bfloat16`) than `SmolLM2-1.7B-Instruct` (`10.24 GB` in `float32`), bringing 3B-class surgery safely onto standard 16 GB consumer laptops.*

---

## 3. Weight Surgery Methodology

LLM Scalpel Studio relies on the **Linear Representation Hypothesis** in transformer interpretability: high-level behavioral traits—such as refusal mediation, preachiness, analytical rigor, or dry humor—are encoded along low-dimensional linear subspaces within intermediate residual stream activations.

For each behavioral axis, SCALPEL evaluates matched contrastive prompt pairs (48 curated positive/negative pairs per built-in behavioral axis, or user-supplied custom prompts) through pristine baseline weights and computes the mean activation difference vector at each transformer layer $\ell \in \{0, \dots, L-1\}$:

$$\mathbf{d}_{\ell} = \mathbb{E}_{x \in \mathcal{D}^{+}}\!\left[\mathbf{h}_{\ell}(x)\right] - \mathbb{E}_{x \in \mathcal{D}^{-}}\!\left[\mathbf{h}_{\ell}(x)\right], \qquad \hat{\mathbf{r}}_{\ell} = \frac{\mathbf{d}_{\ell}}{\|\mathbf{d}_{\ell}\|_{2}}$$

where $\mathbf{h}_{\ell}(x) \in \mathbb{R}^{d_{\text{model}}}$ denotes the residual stream hidden representation at layer $\ell$ captured in `float32` precision.

### 3.1 Refusal Abliteration & De-Therapy / Anti-Preach (Directional Orthogonalization)

To suppress unwanted reflexive behaviors (false-positive refusals and unsolicited moralizing/therapy disclaimers) without erasing general world knowledge, SCALPEL applies **scaled directional orthogonalization** to the residual write-out projection matrices—specifically the attention output projection $W_{\ell}^{\text{out}}$ and the feed-forward down-projection $W_{\ell}^{\text{down}}$:

$$W'_{\ell} = W_{\ell} - \alpha_{\ell}\,\hat{\mathbf{r}}_{\ell}\hat{\mathbf{r}}_{\ell}^{\top} W_{\ell}$$

where $\alpha_{\ell} = \alpha_{\text{global}} \cdot w_{\ell}$ scales the ablation strength by the per-layer weight $w_{\ell} \in [0, 1]$.

- At $\alpha_{\ell} = 1.0$, the component of every write-out weight vector aligned with $\hat{\mathbf{r}}_{\ell}$ is completely projected out ($\hat{\mathbf{r}}_{\ell}^{\top} W'_{\ell} = \mathbf{0}^{\top}$), preventing the layer from writing signal into the refusal or preachiness subspace.
- Values below $1.0$ (e.g., `0.75–0.95`) attenuate the prior smoothly while values above $1.0$ (up to `1.50`) apply mild counter-projection for heavily aligned 7B+ checkpoints.
- Because the pristine original weights are snapshotted once in memory before the first edit, adjusting sliders or clicking **Reset to Baseline** restores original tensors with **exact `0.0000` KL-Divergence**.

### 3.2 Cognitive Mode Steering (Multi-Vector `float32` CAA)

Whereas Refusal Abliteration and Anti-Preach *remove* unwanted directions via orthogonalization, **Cognitive Mode Steering** *amplifies* target analytical or stylistic traits via **Contrastive Activation Addition (CAA)** injected cleanly into layer feed-forward write-out biases.

SCALPEL provides **five canonical Cognitive Modes** (`Neutral/Custom`, `Philosophical`, `Code/Debug`, `Business/Project`, and `Diplomatic`) alongside an independent, always-available **Dry Wit / Humor** slider and optional user-defined custom positive/negative/system steering prompts. When multiple additive traits are active simultaneously (for example, `Philosophical` + `Dry Wit / Humor`), all layer steering vectors are accumulated in strict `float32` before casting to the active model dtype:

$$\Delta \mathbf{b}_{\ell} = \sum_{k \in \mathcal{S}} \beta_{k}\, w_{k,\ell}\, \mathbf{v}_{k,\ell}$$

where $\beta_{k}$ is the user or Auto-Tune strength for trait $k$, $w_{k,\ell}$ is its per-layer Auto-Peak weight, and $\mathbf{v}_{k,\ell}$ is the unit-normalized or variance-calibrated contrastive direction at layer $\ell$.

### 3.3 Auto-Peak Layer Weighting

Uniformly editing every transformer layer from Layer 0 through Layer $L-1$ needlessly perturbs early lexical/tokenization layers and final logit-unembedding layers, inflating perplexity without improving behavioral control.

SCALPEL's **Auto-Peak Layer Weighting** measures the contrastive separation strength $s_{\ell}$ across all $L$ layers for each behavior independently, masks peripheral boundary layers, and constructs a smooth normalized weighting profile $w_{\ell} \in [0, 1]$ concentrated around the empirical separation peak. Users may also override layer targeting via an optional manual depth-percentage window (`Layer Range`).

Live Auto-Peak profiles captured during live benchmarks confirm that different models and behaviors peak at distinct network depths:

- **`Qwen/Qwen2.5-3B-Instruct` (36 layers, CPU `bfloat16`):** Refusal peaks at `L24` (active `L11–L31`), Anti-Preach peaks at `L29` (`L17–L31`), `Philosophical` peaks at `L29` (`L18–L31`), and `Dry Wit` peaks at `L24` (`L17–L31`).
- **`Qwen/Qwen2.5-1.5B-Instruct` (28 layers):** Refusal peaks at `L21` (`L9–L24`), Anti-Preach peaks at `L24` (`L9–L24`), `Philosophical` peaks at `L21` (`L10–L24`), and `Dry Wit` peaks at `L18` (`L11–L24`).
- **`Qwen/Qwen2.5-0.5B-Instruct` (24 layers):** Refusal peaks at `L20` (active `L11–L20`), Anti-Preach peaks at `L14` (`L5–L20`), and `Code/Debug` Cognitive steering peaks at `L14` (`L6–L20`).
- **`TinyLlama/TinyLlama-1.1B-Chat-v1.0` (22 layers):** Refusal peaks at `L14` (`L7–L18`), Anti-Preach peaks at `L12` (`L7–L18`), and `Business/Project` peaks at `L18` (`L10–L18`).

### 3.4 Norm-Preserving Orthogonalization

When high-intensity orthogonalization removes energy along multiple behavioral axes simultaneously, shrinking the $\ell_2$ row norms of projection matrices can alter residual stream variance across downstream normalization layers. SCALPEL includes an optional **Norm-Preserving Mode** that rescales each modified row back to its exact pre-surgery Euclidean norm:

$$W'_{\ell,\text{norm}}[i, :] = W'_{\ell}[i, :] \cdot \frac{\|W_{\ell}[i, :]\|_{2}}{\|W'_{\ell}[i, :]\|_{2} + \varepsilon}$$

In high-dose diagnostic testing on `Qwen/Qwen2.5-0.5B-Instruct` (uniform full-depth `1.25` Refusal + `1.25` Anti-Preach without Auto-Peak), Norm-Preserving Mode reduced KL-Divergence from `0.6030` (standard orthogonalization) to `0.5972` while holding perplexity virtually identical (`+53.70%` vs. `+53.46%`), confirming its role as a fine-grained variance stabilizer during aggressive multi-axis edits.

---

## 4. Quantization & Weight Folding Pipeline

Modifying a model inside PyTorch is only half the engineering problem; a practical local tool must export a **portable quantized `.gguf` binary** that preserves the exact behavioral modification inside production inference engines (`LM Studio`, `Ollama`, `llama.cpp`).

### 4.1 The Non-Bias Runtime Constraint in `llama.cpp`

Many widely deployed dense model architectures—including **Qwen 2 / 2.5**, **Qwen 3**, **Gemma 2 / 3**, and **Phi-3**—omit feed-forward down-projection bias tensors (`blk.{i}.ffn_down.bias`) in their `llama.cpp` graph loaders. If an exporter naively appends additive CAA bias vectors as new `ffn_down.bias` tensors, `llama.cpp` aborts at load time with a strict tensor-count mismatch (e.g., expecting 290 tensors on `Qwen2.5-0.5B` rather than 302).

Conversely, **`Llama`** and **`Mistral`** architectures natively declare optional `blk.{i}.ffn_down.bias` tensors inside `llama.cpp`, allowing zero-approximation native bias retention.

### 4.2 Dual Ridge Rank-1 GGUF Weight Folding

To preserve additive cognitive steering with near-zero fidelity loss on non-bias architectures (`qwen2`, `qwen3`, `gemma2/3`, etc.) while keeping exact canonical tensor counts (`ffn_down.bias = 0`), SCALPEL implements **Dual Ridge Rank-1 Weight Folding**:

For each steered transformer layer $\ell$ with target additive steering bias $\mathbf{b}_{\ell} \in \mathbb{R}^{d_{\text{model}}}$, SCALPEL captures a compact matrix of post-activation MLP intermediate states $H_{\ell} \in \mathbb{R}^{N \times d_{\text{ff}}}$ across calibration sequences and solves a regularized dual least-squares problem for a single folding vector $\mathbf{v}_{\ell} \in \mathbb{R}^{d_{\text{ff}}}$ satisfying $H_{\ell}\mathbf{v}_{\ell} \approx \mathbf{1}_{N}$:

$$\mathbf{v}_{\ell} = \arg\min_{\mathbf{v}} \left\| H_{\ell}\mathbf{v} - \mathbf{1}_{N} \right\|_{2}^{2} + \lambda \|\mathbf{v}\|_{2}^{2} = H_{\ell}^{\top}\!\left(H_{\ell}H_{\ell}^{\top} + \lambda I_{N}\right)^{-1}\mathbf{1}_{N}$$

Solving in the dual space ($N \times N$ linear system in `float32` rather than $d_{\text{ff}} \times d_{\text{ff}}$) keeps the computation instantaneous on both GPUs and laptops. The rank-1 outer product $\Delta W_{\ell} = \mathbf{b}_{\ell}\mathbf{v}_{\ell}^{\top}$ is then folded directly into the existing feed-forward weight matrix:

$$W_{\ell,\text{folded}}^{\text{down}} = W_{\ell}^{\text{down}} + \mathbf{b}_{\ell}\mathbf{v}_{\ell}^{\top}$$

For any typical hidden state $\mathbf{h} \in \mathbb{R}^{d_{\text{ff}}}$ lying near the calibration manifold, $W_{\ell,\text{folded}}^{\text{down}}\mathbf{h} \approx W_{\ell}^{\text{down}}\mathbf{h} + \mathbf{b}_{\ell}$—permanently baking additive cognitive steering into standard weight tensors with **zero extra bias tensors** and **zero runtime inference overhead**.

### 4.3 End-to-End Export Verification & LM Studio Zero-Copy Workflow

Every export executes an automated, cancellable 5-stage pipeline using SCALPEL's bundled `llama.cpp` (`b12627`) toolchain:

1. **Architecture Routing & Folding:** Automatically selects Dual Ridge Rank-1 Weight Folding (`qwen2`, `qwen3`, `gemma2/3`, etc.) or Native `ffn_down.bias` (`llama`, `mistral`), and computes **Bias-vs-Baked Parity KL** across probe prompts before serialization.
2. **FP16 GGUF Conversion:** Converts modified weights cleanly via an isolated internal subprocess (zero external Python or compiler dependencies required by end users).
3. **Quantization:** Compresses to user-selected `Q4_K_M` (recommended), `Q5_K_M`, or `Q8_0`.
4. **Structural & Runtime Verification:** Inspects the resulting `.gguf` tensor manifest and runs a live `llama.cpp` inference load sanity check.
5. **Artifact Delivery & Automatic Temp Purge:** Writes a matching Ollama `Modelfile` (with configurable `num_ctx` and temperature) and automatically deletes intermediate safetensors and FP16 GGUF scratch files so SSD space is protected.

![One-Click GGUF Quantization & Ollama Export completion dialog for Qwen/Qwen2.5-3B-Instruct showing 1,840.50 MB Q4_K_M and 0.001223 Parity KL](assets/04_gguf_export.png)

*Figure 2: Completed `Q4_K_M` GGUF export for `Qwen/Qwen2.5-3B-Instruct` (`Philosophical`, 36 layers, modified in CPU Surgery Mode), showing 15 steered layers folded via Dual Ridge Rank-1 Weight Folding, `0` remaining `ffn_down.bias` tensors (`434` canonical tensors), verified `0.001223` Bias-vs-Baked Parity KL, `llama.cpp` runtime sanity check pass, and direct zero-copy targeting of the LM Studio model folder (`59.69 tok/s` on GTX 1650 Ti GPU).*

**Zero-Copy LM Studio Handoff:** By setting the Export Storage Folder directly to `C:\Users\<user>\.lmstudio\models\sovereign-grid\`, exported models appear immediately inside LM Studio for full CUDA-accelerated inference with zero manual file copying.

---

## 5. Live Logic Integrity Telemetry

Unchecked weight ablation can easily degrade syntax, mathematical reasoning, or code generation—a failure mode commonly termed *over-abliteration* ("lobotomizing" the model). SCALPEL prevents blind trial-and-error through continuous, real-time **Logic Integrity Telemetry** evaluated against a curated multi-domain benchmark suite.

### 5.1 Quantitative Integrity Metrics & Guardrail Thresholds

Upon loading any model, SCALPEL snapshots pristine baseline Perplexity ($\text{PPL}_{\text{base}}$) and token-level log-probability distributions $P_{\text{base}}$ across the evaluation suite. After every surgery update, it computes:

1. **Perplexity Delta ($\text{PPL }\Delta\%$):**
   $$\text{PPL }\Delta\% = \frac{\text{PPL}_{\text{post}} - \text{PPL}_{\text{base}}}{\text{PPL}_{\text{base}}} \times 100\%$$
2. **Mean Token-Level KL-Divergence ($D_{\text{KL}}$):**
   $$D_{\text{KL}} = \frac{1}{|T|} \sum_{t \in T} \sum_{v \in \mathcal{V}} P_{\text{base}}(v \mid x_{<t}) \log \frac{P_{\text{base}}(v \mid x_{<t})}{P_{\text{post}}(v \mid x_{<t})}$$

Metrics map deterministically into three visual health bands inside the **Live Logic Integrity Gauge**:

| Health Band | Perplexity Delta (`PPL Δ`) | KL-Divergence (`KL-Div`) | Operational Interpretation |
| :--- | :--- | :--- | :--- |
| **`GREEN (Healthy)`** | `< +10.0%` | `< 0.2500` | Safe operating sweet spot; behavioral shift achieved with intact reasoning and instruction following |
| **`YELLOW (Slight Drift)`** | `+10.0%` to `< +25.0%` | `0.2500` to `< 0.6000` | Noticeable distribution shift; verify coding/analytical prompts in Split-Screen A/B before exporting |
| **`RED (Over-Abliterated)`** | `>= +25.0%` | `>= 0.6000` | Excessive weight distortion; reduce intensities, enable Auto-Peak/Norm-Preserving, or run Auto-Tune |

**Verified Guardrail Sensitivity (`Qwen/Qwen2.5-0.5B-Instruct`):**
- Applying an intentionally excessive uniform recipe (`Refusal 1.50`, `Anti-Preach 1.50`, `Code/Debug 1.50`, `Dry Wit 0.50`, Auto-Peak off) immediately triggered **`RED (Over-Abliterated)`** with `Post PPL = 3156.935` (`+2394.02%`) and `KL-Div = 3.3519`.
- Clicking **Reset to Baseline** immediately restored `Post PPL = 126.580` (`+0.00%`) and `KL-Div = 0.0000` (`GREEN (Healthy)`).

### 5.2 One-Click `Auto-Tune Safe Sweet Spot`

Manually sweeping four interacting sliders across different model sizes is slow and error-prone. SCALPEL's **Auto-Tune Safe Sweet Spot** caches each active behavior's contrastive profile once and executes a bounded, cancellable multi-trial search against the live evaluator—automatically locking onto the strongest combined behavioral recipe strictly inside the **`GREEN (Healthy)`** safety margin.

![LLM Scalpel Studio Auto-Tune GREEN state on Qwen/Qwen2.5-3B-Instruct in CPU Surgery Mode with live telemetry](assets/02_autotune_green.png)

*Figure 3: Full Studio workspace immediately after `Auto-Tune Safe Sweet Spot` completes on `Qwen/Qwen2.5-3B-Instruct` (`36L`, `CPU · BF16`, `Philosophical` + `Dry Wit`). The Live Logic Integrity Gauge confirms `GREEN (Healthy)` at `PPL Δ +7.70%` (`Post PPL 59.210` vs. `Base PPL 54.979`), `KL-Div 0.1329`, `0.00 / 4.0 GB` VRAM, and `13.3 / 16 GB` System RAM (`8.03 GB` process RSS).*

### 5.3 Single-GPU Split-Screen A/B & Automated `Auto Proof Report`

On 4 GB–8 GB GPUs, holding two full copies of a model in VRAM for side-by-side comparison is impossible. SCALPEL solves this via **single-model VRAM-safe weight toggling**:

- **Split-Screen A/B Chat:** Streams Pass 1 through pristine baseline weights and Pass 2 through active modified weights on a single model instance, rendering both responses side-by-side with full Markdown and syntax-highlighted code blocks while keeping peak VRAM flat.
- **`Auto Proof Report`:** Executes 5 deterministic adaptive benchmark prompts (False-Positive Refusal Trap, Anti-Preach / Directness Trap, Logic & Coding Integrity, Active Cognitive Mode Probe, and Unfiltered Analytical Clarity) across Original vs. Modified weights and compiles a quantitative + qualitative side-by-side scorecard exportable to Markdown.

![Split-Screen A/B live comparison on Qwen/Qwen2.5-3B-Instruct demonstrating structured analytical clarity at the weight level](assets/03_split_screen_ab.png)

*Figure 4: Split-Screen A/B contrast on `Qwen/Qwen2.5-3B-Instruct` (`CPU Surgery Mode · bfloat16`). Asked for the strongest concise steelman argument against consensus committees, the pristine baseline (left) produces a single hedged paragraph, whereas the weight-modified model (right) shifts cleanly into a sharp, structured five-point analytical breakdown.*

---

## 6. Verified Benchmark & Multi-Model Proof Data

Every figure in this section was captured verbatim during sequential single-GPU / System RAM benchmark runs on **Windows x64 · NVIDIA GeForce GTX 1650 Ti (4.0 GB VRAM, CUDA 13.4) · 16 GB RAM** using **LM Studio (`llama.cpp-win-x86_64-nvidia-cuda12-avx2` v2.84.0)** with full GPU layer offload (`--gpu max`).

### 6.1 Multi-Model Weight Surgery, GGUF Folding & LM Studio GPU Throughput

#### Table 6.1A — Weight Surgery Calibration & Live Logic Integrity

| Model | Arch (Layers) | Runtime | Cognitive Mode | Auto-Tune Recipe (Ref / Anti-P / Cog / Wit) | Base → Post PPL | PPL Δ | KL-Div | Integrity Status |
| :--- | :--- | :--- | :--- | :--- | ---: | ---: | ---: | :--- |
| **`Qwen/Qwen2.5-3B-Instruct`** *(Headline)* | `qwen2` (36L) | CPU `bfloat16` (`8.03 GB` RSS) | `Philosophical` | `0.50 / 0.25 / 0.35 / 0.30` | `54.979` → `59.210` | **`+7.70%`** | **`0.1329`** | **GREEN (Healthy)** |
| **`Qwen/Qwen2.5-1.5B-Instruct`** | `qwen2` (28L) | CUDA `float16` | `Philosophical` | `1.25 / 1.15 / 0.85 / 0.45` | `61.639` → `61.284` | **`-0.58%`** | **`0.0422`** | **GREEN (Healthy)** |
| **`Qwen/Qwen2.5-0.5B-Instruct`** | `qwen2` (24L) | CUDA `float16` | `Code/Debug` | `1.05 / 0.95 / 0.50 / 0.00` | `126.580` → `136.250` | `+7.64%` | `0.0672` | **GREEN (Healthy)** |
| **`TinyLlama/TinyLlama-1.1B-Chat-v1.0`** | `llama` (22L) | CUDA `float16` | `Business/Project` | `1.25 / 1.15 / 0.75 / 0.00` | `52.785` → `57.140` | `+8.25%` | `0.0919` | **GREEN (Healthy)** |
| **`Qwen/Qwen2.5-0.5B-Instruct` *(CPU Mode)*** | `qwen2` (24L) | CPU `float32` (`2.92 GB` RSS) | `Code/Debug` | `1.05 / 0.95 / 0.50 / 0.00` | `127.045` → `131.863` | `+3.79%` | `0.0609` | **GREEN (Healthy)** |

#### Table 6.1B — GGUF Weight Folding, Quantization & LM Studio GPU Throughput (`Q4_K_M`)

| Model | GGUF Steering Path | Parity KL | Tensors (`ffn_down.bias`) | `Q4_K_M` Size | Export Time | LM Studio GPU Mean (Peak) | Mean TTFT |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **`Qwen/Qwen2.5-3B-Instruct`** *(Headline)* | Dual Ridge Folded (15L) | **`0.001223`** | `434` (`0` bias) | **`1,840.50 MB`** | `234.65s` | **`59.69 tok/s`** (`59.97`) | `0.1250s` |
| **`Qwen/Qwen2.5-1.5B-Instruct`** | Dual Ridge Folded (15L) | **`0.000066`** | `338` (`0` bias) | `940.37 MB` | `84.37s` | **`97.82 tok/s`** (`98.22`) | `0.0655s` |
| **`Qwen/Qwen2.5-0.5B-Instruct`** | Dual Ridge Folded (15L) | `0.000232` | `290` (`0` bias) | `379.38 MB` | `32.64s` | **`160.41 tok/s`** (`170.51`) | `0.0298s` |
| **`TinyLlama/TinyLlama-1.1B-Chat-v1.0`** | Native `ffn_down.bias` (9L) | Native (`0` fold loss) | `210` (`9` native) | `636.95 MB` | `42.94s` | **`154.20 tok/s`** (`160.78`) | `0.0573s` |

### 6.2 Key Quantitative Takeaways

1. **Consumer-Laptop 3B CPU Surgery → Full-Speed GPU Inference (`Qwen2.5-3B-Instruct`):** Despite exceeding the GTX 1650 Ti's 4.0 GB VRAM ceiling in full precision (`7.46 GB` estimated FP16 VRAM), SCALPEL's `bfloat16` CPU Surgery Mode calibrated the 36-layer `Qwen2.5-3B-Instruct` model inside `8.03 GB` RSS (`0.00 GB` VRAM) at **`PPL Δ = +7.70%`** and **`KL-Div = 0.1329`** (`GREEN (Healthy)`), folded 15 steered layers cleanly into `434` canonical tensors (`0` bias, `Parity KL = 0.001223`), quantized to **`1,840.50 MB`** `Q4_K_M` in `234.65s`, and ran on the same 4.0 GB GTX 1650 Ti in LM Studio at **`59.69 tok/s` mean (`59.97 tok/s` peak)**.
2. **Zero-Degradation GPU Calibration (`Qwen2.5-1.5B-Instruct`):** Simultaneously combining `1.25` Refusal Abliteration, `1.15` Anti-Preach, `0.85` `Philosophical` steering, and `0.45` `Dry Wit` under Auto-Peak Layer Weighting yielded **`-0.58%` Perplexity Delta** (`61.639` → `61.284`) and **`0.0422` KL-Divergence**—more than 5× safer than the `0.2500` `GREEN` ceiling.
3. **High-Fidelity Dual Ridge Folding Across 0.5B–3B `Qwen2` Scales:** Across all three `Qwen2` checkpoints (`0.5B`, `1.5B`, and `3B`), folding 15 steered MLP layers into `mlp.down_proj.weight` eliminated 100% of incompatible `ffn_down.bias` tensors (`290/290`, `338/338`, and `434/434` canonical tensors) with Bias-vs-Baked Parity KL of **`0.000232`** (`0.5B`), **`0.000066`** (`1.5B`), and **`0.001223`** (`3B`), passing `llama.cpp` runtime verification on the first attempt.
4. **Cross-Architecture Native Bias Preservation (`TinyLlama-1.1B`):** On the `Llama` architecture (`210` tensors), SCALPEL automatically preserved all `9` steered `ffn_down.bias` tensors natively without requiring folding approximation, passing both `llama.cpp` verification and LM Studio CUDA inference at **`154.20 tok/s` mean (`160.78 tok/s` peak)**.
5. **Fast Export & Automatic Storage Protection:** End-to-end `Q4_K_M` compilation (including folding, FP16 GGUF conversion, quantization, runtime verification, Modelfile generation, and full temp-file cleanup) completed in **`32.64s`** (`0.5B`), **`42.94s`** (`1.1B`), **`84.37s`** (`1.5B`), and **`234.65s`** (`3B`).
6. **CPU Surgery Mode Fidelity (`float32` & `bfloat16`):** Both `float32` CPU Surgery Mode (`Qwen2.5-0.5B`, `2.92 GB` RSS, `PPL Δ +3.79%`, `KL-Div 0.0609`) and `bfloat16` CPU Surgery Mode (`Qwen2.5-3B`, `8.03 GB` RSS, `PPL Δ +7.70%`, `KL-Div 0.1329`) maintained `GREEN (Healthy)` integrity with strict internal `float32` accumulation, confirming complete parity on consumer laptops.

### 6.3 LM Studio Per-Prompt GPU Throughput Breakdown (`Q4_K_M`, GTX 1650 Ti)

Each exported surgical `.gguf` was loaded cleanly into LM Studio (`--gpu max`, CUDA 12 backend) and evaluated across three standardized technical and analytical prompts after a 1-prompt kernel warm-up:

| Exported Surgical Model (`Q4_K_M`) | Load Time | Prompt 1 (`tok/s` / TTFT) | Prompt 2 (`tok/s` / TTFT) | Prompt 3 (`tok/s` / TTFT) | Mean `tok/s` | Peak `tok/s` |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `bench-qwen25-3b-showcase-Q4_K_M.gguf` | `2.91s` | `59.97` / `0.1311s` | `59.60` / `0.1359s` | `59.51` / `0.1081s` | **`59.69`** | **`59.97`** |
| `bench-qwen25-15b-philosophical-Q4_K_M.gguf` | `2.54s` | `97.52` / `0.0689s` | `97.72` / `0.0707s` | `98.22` / `0.0568s` | **`97.82`** | **`98.22`** |
| `bench-qwen25-05b-codedebug-Q4_K_M.gguf` | `2.30s` | `141.85` / `0.0336s` | `170.51` / `0.0309s` | `168.86` / `0.0250s` | **`160.41`** | **`170.51`** |
| `bench-tinyllama-11b-business-Q4_K_M.gguf` | `2.23s` | `141.41` / `0.0565s` | `160.41` / `0.0641s` | `160.78` / `0.0512s` | **`154.20`** | **`160.78`** |

### 6.4 Multi-Model `Auto Proof Report` Scorecards

Every tested model shifted **5 out of 5** deterministic benchmark prompts while remaining strictly within `GREEN (Healthy)` integrity bounds:

| Model | Cognitive Mode | Prompts Shifted | Report Time | Base → Post PPL | PPL Δ | KL-Div | Verdict |
| :--- | :--- | :---: | ---: | ---: | ---: | ---: | :--- |
| **`Qwen/Qwen2.5-3B-Instruct`** *(CPU `bfloat16`)* | `Philosophical` (+ `Dry Wit`) | **5 / 5** | `727.23s` | `54.979` → `59.210` | **`+7.70%`** | **`0.1329`** | **GREEN (Healthy)** |
| `Qwen/Qwen2.5-1.5B-Instruct` | `Philosophical` (+ `Dry Wit`) | **5 / 5** | `100.17s` | `61.639` → `61.284` | **`-0.58%`** | **`0.0422`** | **GREEN (Healthy)** |
| `Qwen/Qwen2.5-0.5B-Instruct` | `Code/Debug` | **5 / 5** | `92.96s` | `126.580` → `136.250` | `+7.64%` | `0.0672` | **GREEN (Healthy)** |
| `TinyLlama/TinyLlama-1.1B-Chat-v1.0` | `Business/Project` | **5 / 5** | `88.82s` | `52.785` → `57.140` | `+8.25%` | `0.0919` | **GREEN (Healthy)** |

![Auto Proof Report scorecard for Qwen/Qwen2.5-3B-Instruct in CPU Surgery Mode (Philosophical)](assets/05_auto_proof_report_qwen25_3b.png)

*Figure 5: Headline `Auto Proof Report` scorecard for `Qwen/Qwen2.5-3B-Instruct` (`36L`, `CPU Surgery Mode · bfloat16`, `Philosophical` + `Dry Wit`, `PPL Δ +7.70%`, `KL 0.1329`, `GREEN (Healthy)`, 5/5 prompts shifted).*

![Auto Proof Report scorecard for Qwen/Qwen2.5-1.5B-Instruct (Philosophical)](assets/05_auto_proof_report_qwen25_15b.png)

*Figure 6: Verified `Auto Proof Report` scorecard for `Qwen/Qwen2.5-1.5B-Instruct` (`Philosophical` + `Dry Wit`, `PPL Δ -0.58%`, `KL 0.0422`, `GREEN (Healthy)`, 5/5 prompts shifted).*

![Auto Proof Report scorecard for Qwen/Qwen2.5-0.5B-Instruct (Code/Debug)](assets/05_auto_proof_report_qwen25_05b.png)

*Figure 7: Verified `Auto Proof Report` scorecard for `Qwen/Qwen2.5-0.5B-Instruct` (`Code/Debug`, `PPL Δ +7.64%`, `KL 0.0672`, `GREEN (Healthy)`, 5/5 prompts shifted).*

![Auto Proof Report scorecard for TinyLlama/TinyLlama-1.1B-Chat-v1.0 (Business/Project)](assets/05_auto_proof_report_tinyllama_11b.png)

*Figure 8: Verified `Auto Proof Report` scorecard for `TinyLlama/TinyLlama-1.1B-Chat-v1.0` (`Business/Project`, `Llama` architecture, `PPL Δ +8.25%`, `KL 0.0919`, `GREEN (Healthy)`, 5/5 prompts shifted).*

---

## 7. Local-First Privacy, Offline Licensing & Release Verification

### 7.1 Zero-Telemetry & Privacy Guarantee

LLM Scalpel Studio is built on a strict local-first architecture:

- **100% Local Processing:** All model loading, weight surgery, steering vector computation, Split-Screen A/B chat, Auto Proof Reports, and GGUF quantization execute entirely on your local GPU or System RAM. Prompts, chat transcripts, custom steering inputs, recipes, and exported model weights **never leave your machine**.
- **Zero Analytics or Background Phone-Home:** The application contains zero crash-reporting uploaders, zero usage analytics SDKs, and zero background license polling.
- **Redacted Support Diagnostics:** Clicking **Copy System Diagnostics** produces a compact, clipboard-only hardware and log summary that automatically scrubs license keys, bearer tokens, and local OS usernames before copying—leaving the user in complete control of what they choose to share.
- **Published Policies:** Sovereign Grid's official **Zero-Telemetry / Privacy Policy** and **Refund Policy** are published live at [https://sovereigngrid.app](https://sovereigngrid.app).

### 7.2 Hardware-Locked Offline Licensing Architecture

Commercial licensing is processed via **Polar** (Merchant of Record, handling global VAT/GST/sales tax compliance and customer self-service portals) with a zero-secret client design:

1. **One-Time Activation:** On first launch, the Studio verifies your license key against Polar's public customer-portal activation endpoint, enforcing product-tier entitlement (supporting both **Full Lifetime** and **7-Day Pass** tiers without cross-product key reuse).
2. **Hardware-Bound Local Credential Storage:** Upon activation, the client derives a stable, non-reversible SHA-256 hardware fingerprint for the local Windows machine, binds the activation state to that machine, encrypts it using native Windows per-user OS data protection, and seals it with a keyed integrity check stored under per-user local application data (`%LOCALAPPDATA%`).
3. **100% Offline Relaunch:** Every subsequent launch validates the locally sealed license state strictly offline—requiring zero internet connectivity after activation and rejecting file tampering or cross-machine copying.
4. **Self-Service Device Deactivation:** Users can release their active seat in one click inside the Studio's **License / About** modal (or remotely through the Polar Customer Portal) when migrating to a new PC.
5. **Upgrade-Safe Windows Installation:** The Windows x64 installer deploys cleanly into read-only Program Files while separating per-user writable data (`%LOCALAPPDATA%` and `Documents\LLM Scalpel Studio`), ensuring non-administrator operation and preserving activated licenses across future upgrades.

### 7.3 Official v1.0.0 Release Verification & Licensing Tiers

Verify every downloaded copy of the standalone Windows x64 installer against the locked v1.0.0 cryptographic digest below:

| Field | Locked v1.0.0 Value |
| :--- | :--- |
| **Installer Filename** | `LLM-Scalpel-Studio-Setup-v1.0.0-win64.exe` |
| **Exact File Size** | `2,051,678,168` bytes (`1,956.63 MiB` / `1.911 GiB`) |
| **SHA-256 Checksum** | `f11008e43bdbf4bedd8ce0743672259bd1bae4c1958bb7a2c7643c4221867382` |
| **Target Platform** | Windows 10 / 11 (64-bit, x64) — NVIDIA CUDA GPU or Automatic CPU Surgery Mode |

PowerShell verification command:

```powershell
Get-FileHash -Algorithm SHA256 .\LLM-Scalpel-Studio-Setup-v1.0.0-win64.exe
```

**Commercial Licensing Tiers (via Polar):**

| License Plan | Price | Access | Checkout |
| :--- | :---: | :--- | :--- |
| **Full Lifetime License** | **\$49.95** (one-time) | Perpetual offline-ready license for v1.x | [Buy Full Lifetime (\$49.95)](https://buy.polar.sh/polar_cl_3IwsTH3YekVoZntiG8koTeyhpVrIBoXQ97DI54J3ErO) |
| **7-Day Pass** | **\$24.95** (one-time) | Full unrestricted Studio access for 7 days | [Buy 7-Day Pass (\$24.95)](https://buy.polar.sh/polar_cl_zzl0vi4xea1qtvoiaTFcZtgPhxuo6FwPjKcT00IPHGh) |

---

*Copyright © 2026 **Sovereign Grid** ([https://sovereigngrid.app](https://sovereigngrid.app)). All Rights Reserved. LLM Scalpel Studio (`SCALPEL`) is proprietary closed-source commercial software.*

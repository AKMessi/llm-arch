<div align="center">

<br />

<img src="public/og-image.png" alt="ARCHITECTON — Interactive LLM Architecture Playground" width="840" />

<br />

# ARCHITECTON

### Interactive Drag-and-Drop LLM Architecture Studio

**Combine 62 real architectural blocks across 7 decoder stages — Mistral 5 Gated DeltaProduct & Sparse MQA, Qwen4 Sparse Attention (QSA), MiniMax M4 MSA2, GLM-5.4 & Inkling 2 Sandwich Loop MoE, Gated MLA + IndexShare, DiffTPA, Mamba-3 & Mamba-2 SSM, Shortcut MoE + N-Gram/Engram Tables, Latent MoE, QK-Norm, mHC Hyper-Connections, MTP heads & 10 tokenizers — and watch real KV-cache, VRAM, GPU fit, schematic diagrams, and PyTorch code react live.**

Grounded in all **146 open-weight models** from [Sebastian Raschka's LLM Architecture Gallery](https://sebastianraschka.com/llm-architecture-gallery/).

<br />

[![Live Playground](https://img.shields.io/badge/Live_Playground-llmarch.online-ea580c?style=for-the-badge&logo=vercel&logoColor=white)](https://llmarch.online)
[![GitHub Stars](https://img.shields.io/github/stars/AKMessi/llm-arch?style=for-the-badge&color=15171c&logo=github)](https://github.com/AKMessi/llm-arch/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-059669?style=for-the-badge)](./LICENSE)
[![Models](https://img.shields.io/badge/Gallery_Catalog-146_Real_LLMs-2563eb?style=for-the-badge)](https://sebastianraschka.com/llm-architecture-gallery/)

<p>
  <a href="#-try-these-5-second-experiments">5-Second Experiments</a> &nbsp;·&nbsp;
  <a href="#-visual-tour">Visual Tour</a> &nbsp;·&nbsp;
  <a href="#-62-modular-blocks-across-7-stages">62 Blocks</a> &nbsp;·&nbsp;
  <a href="#-real-ml-systems-physics">Physics Engine</a> &nbsp;·&nbsp;
  <a href="#-quick-start">Quick Start</a> &nbsp;·&nbsp;
  <a href="#-contributing">Contributing</a>
</p>

</div>

---

## Why ARCHITECTON?

Static LLM architecture diagrams show you *what* a model looks like. They don't let you feel *why* modern models made those trade-offs.

- What actually happens to KV-cache and single-GPU fit when you drop **DeepSeek's Multi-Head Latent Attention (MLA)** into **Llama 3 8B**?
- How flat does the `4K → 1M` memory curve get when you replace 75% of attention layers with **Qwen3.5's 3:1 Gated DeltaNet** or **Nemotron 3's Mamba-2 SSM**?
- How much embedding overhead does **Gemma's 262k SentencePiece vocabulary** cost on a 3B edge model if you forget **Weight-Tying**?

**ARCHITECTON** turns modern open-weight LLM design into a live, tactile, Swiss-blueprint engineering workbench — running **100% client-side in your browser** with zero signup and zero backend.

---

## ⚡ Try These 5-Second Experiments

Open **[llmarch.online](https://llmarch.online)** and try any of these live:

| Experiment | What You Drag / Toggle | Live Result You See Immediately |
| :--- | :--- | :--- |
| **Llama 3 + DeepSeek MLA** | Start on `Llama 3 8B` → drop **MLA** into Stage 04 | KV-cache drops **72%** (`128 → 36.0 KiB/tok`), **1× RTX 4090** flips `OOM → Fits (80%)`, **1× H100 concurrency jumps 4×** (`3 → 12 users`), SVG schematic morphs to `c_KV(512) ⊕ k_R(64)` |
| **Mistral 5 Flash (422B)** | Load `Mistral 5 Flash (422B)` from Presets | **40 Gated DeltaProduct + 12 Sparse MQA (DSA)** + parallel shortcut LatentMoE (`10/512`), hitting **`~15 KiB/tok`** KV at **1M context** |
| **Qwen4 35B-A3B (1M)** | Load `Qwen4 35B-A3B (1M)` from Presets | **30 Gated DeltaNet + 10 Qwen Sparse Attention (QSA)**, 4-branch gated residuals, Layer-2 n-gram PLE & **`20.6 KiB/tok`** KV |
| **MiniMax M4 (2.74T · MSA2)** | Load `MiniMax M4 (2.74T)` from Presets | **2.74T Sparse MoE (`2.4%` active)** with **MSA2 shared-KV MQA + 4× pooled sparse indexer**, keeping KV-cache at **`38.3 KiB/tok`** across 68 layers at **1M context** |
| **GigaChat 4 (708B MIT)** | Load `GigaChat 4 (708B MIT)` from Presets | **3:1 Gated DeltaNet + Gated MLA/DSA** fusion (`48 DeltaNet + 16 MLA/DSA`) achieving **`~20 KiB/tok`** on a 708B MIT-licensed MoE |
| **Z.ai GLM-5.4 Loop Transformer** | Load `GLM-5.4 (Loop 750B)` from Presets | **Sandwich Loop layout (`26 + 28×2 + 24 = 106 eff. layers`)** in a 78-layer 750B MoE footprint, **`β_k` progressive gates**, **`93 KiB/tok` MLA/DSA (21 IndexShare) + Pass-2 SWA(128)** hybrid KV at **1M context** |
| **LongCat-2.5 1.6T (MIT)** | Load `LongCat-2.5 (1.6T MIT)` from Presets | **768-expert Shortcut MoE + O(1) N-Gram/Engram tables** (`~3%` active), **Gated MLA + IndexShare**, `95 KiB/tok` KV at `524K` context |
| **Olala v1.0 Mini (Mamba-3 + DiffTPA)** | Load `Olala v1.0 Mini (7A1B)` from Presets | **`29 Mamba-3 SSM + 7 DiffTPA`** rank-4 differential tensor-product attention + LatentMoE (`~15 KiB/tok` ultra-lean KV) |
| **Frontier 1M-Context Hybrid** | Load `Qwen3.5 397B` or `Nemotron 3 Super` | **60-layer color-coded hybrid ribbon**, `8–30 KiB/tok` KV-cache, flat `4K → 1M` scaling curve vs. baseline MHA |
| **Zero-KV Infinite Streamer** | Drop **Pure xLSTM / mLSTM** into Stage 05 | KV-cache hits **`0 B/token`**, enabling **400+ concurrent 256K streams** on 1× H100 |
| **Recurrent-Depth Thinker** | Drop **Looped Depth Sharing (`×4`)** into Stage 06 | **128 effective reasoning layers** inside an 8B physical weight footprint |
| **2019 → 2026 Time Machine** | Load `GPT-2 XL (2019)` → follow the **Advisor** & **Mission 03** | Modernize `300 KiB/tok · 1K ctx` step-by-step into a modern `≥128K` architecture |

---

## 🎨 Visual Tour

### 1. Interactive Drag-and-Drop Canvas & Dynamic Schematic (Warm Drafting Paper)
Drag any block from the left Module Library onto its matching stage — hover previews exact `ΔKV` and `ΔActive Params` before you release, while the live SVG schematic, layer ribbon, KV scaling curve, and 146-Model Gallery Match Radar update instantaneously.

![Warm Archival Drafting Paper Mode — Llama 3 with MLA](docs/preview-paper.png)

### 2. Obsidian Blueprint Dark Mode & DeepSeek V4-Pro (`1.42T · 8.3 KiB/tok · 4-Lane mHC`)
Switch seamlessly between **Archival Drafting Paper** and **Obsidian Blueprint** mode. Inspect cutting-edge 2026 topologies including 4-lane **mHC Hyper-Connections**, **CSA/HCA** ultra-compressed latents, Fine-Grained MoE + Shared Experts, and **MTP-k** speculative heads.

![Obsidian Blueprint Dark Mode — DeepSeek V4-Pro](docs/preview-obsidian.png)

### 3. 146-Model Pareto Frontier & Gallery Adoption Explorer
Every real model from Sebastian Raschka's 146-model gallery is plotted on a log-scale **Total Parameters vs. KV-Cache/token** Pareto chart with **your custom build tracked live as a vermilion crosshair star**. Click any dot on the frontier to clone and remix that real model onto your canvas.

![146-Model Pareto Frontier and Concept Adoption](docs/preview-pareto.png)

### 4. One-Click Shareable 2× Retina Architecture Spec Card PNG
Export publication-grade `2400×1350px` Poster Cards (Paper or Obsidian style) with auto-classified architectural archetypes, 5 hero telemetry KPIs, all 7 stage specs, miniature layer topology ribbon, and Gallery DNA match %.

![Exported 2x Retina Obsidian Spec Card PNG](docs/preview-speccard.png)

---

## 🧩 62 Modular Blocks Across 7 Stages

| Stage | Available Draggable Modules | Representative Models |
| :--- | :--- | :--- |
| **01 · Tokenizer & Vocab** | Compact 32k · GPT-2 BPE 50k · tiktoken 128k · DeepSeek BPE 129k · Tekken 131k · Qwen BPE 152k · **GLM-5 BPE 155k** · **o200k / Inkling 200k** · Ultra-Wide BPE 248k · SentencePiece 262k | Mistral 5, Qwen4, Muse Glimmer 1.5, DeepSeek V4.1, Amazon Ergo, GLM-5.4, Inkling 2, Gemma 4 |
| **02 · Position & Embeddings** | Learned AbsPos · RoPE · YaRN / LongRoPE · Partial RoPE (`p-RoPE`) · Local-RoPE + Global-NoPE · Pure NoPE · RoPE + Per-Layer Embeddings (`PLE`) | Mistral 5, Qwen4, Muse Glimmer 1.5, InfiX-V1, Amazon Ergo, Gemma 4, Marin Mochi, Olmicro 2.7B |
| **03 · Norm & Residual Flow** | Pre-LayerNorm · Pre-RMSNorm · Pre-RMSNorm + QK-Norm · Peri-Norm (`4× RMSNorm`) · Post-RMSNorm + QK-Norm · **mHC 4-Lane Hyper-Connections** · Attention Residuals + Gate · **Gated Progressive Loop (`β_k`)** | Qwen4, DeepSeek V4.1-Flash-1214, Muse Glimmer 1.5, MiniMax M4, Gemma 4, AliceAI 80B, GLM-5.4 |
| **04 · Primary Sequence Mixer** | MHA · MQA · GQA · Sink-Free Gated GQA (`σ`) · **MLA** · **MLA + DSA** · **MLA/DSA + LoopKV (`SWA 128`)** · **Gated MLA + IndexCache** · **DiffTPA (Rank-4)** · **MSA2 Pooled-Sparse MQA** · **Sparse MQA + DSA** · **Qwen QSA** · **CSA / HCA** · Cross-Layer KV Sharing | Mistral 5 Flash/Nano, Qwen4, MiniMax M4, GigaChat 4, GLM-5.4, Tencent Hy4, LongCat-2.5, DeepSeek V4.1 |
| **05 · Hybrid Layer Interleave** | Uniform Stack · Sliding-Window / Global (`1:1`–`6:1`) · **Gated DeltaNet** · **Gated DeltaProduct** · **Kimi Delta Attention (KDA)** · **Mamba-2 SSM** · **Mamba-3 SSM** · LIV ShortConv · **Pure xLSTM / mLSTM** | Mistral 5 Flash/Nano, Qwen4, Muse Glimmer 1.5, InfiX-V1, GigaChat 4, AliceAI 80B, Nemotron 3, Olala v1.0 |
| **06 · Feed-Forward / MoE** | Classic GELU MLP · Dense SwiGLU · Dense GeGLU · Sparse MoE (Top-k) · Fine-Grained MoE + Shared · **Latent MoE** · **Looped Depth (`×K`)** · **Looped Sparse MoE (Sandwich `×K`)** · **Shortcut MoE + N-Gram / Engram** | Mistral 5, Qwen4, MiniMax M4, InfiX-V1, Amazon Ergo, GigaChat 4, GLM-5.4, LongCat-2.5, DeepSeek V4.1 |
| **07 · LM Head & Objectives** | Untied Linear LM Head · Weight-Tied Embeddings · **Multi-Token Prediction (`MTP-k`)** · Tied + Logit Soft-Cap · MTP + Learned Attention Sinks | Mistral 5, Qwen4, InfiX-V1, GigaChat 4, DeepSeek V4.1, GLM-5.4, LongCat-2.5, GPT-OSS |

---

## 🎯 Additional Interactive Studio Modules

- **Live Token Forward-Pass Tracer:** Step a single token (`"attention"`, `#48291`) through Stages `1 → 7` with synchronized pipeline & schematic highlights, exact tensor shapes, memory reads (MB/GB), and microsecond stage latency shares.
- **8 ML Systems Design Missions:** Live-evaluated engineering challenges (*Single RTX 4090 Monster*, *Million-Token Context Survivor*, *2019 → 2026 Modernization*, *5%-Active Frontier Titan*, *Sink-Free Deep Dense*, *262k Polyglot Edge Diet*, *Recurrent-Depth Reasoning*, *Zero-KV Infinite Streamer*) with a pinnable live HUD and persistent local progress.
- **Attention Matrix & Live Tokenizer Sandbox:** Hoverable `16×16` causal / SWA / Top-k DSA / QSA / MSA2 / DeltaNet / DeltaProduct / Mamba-2 / Mamba-3 / Attention-Sink heatmap + live head-to-head tokenizer compression comparator across code, prose, multilingual math, and JSON.
- **Diff & Surgical Cherry-Pick Arena:** Benchmark your active Blueprint A against any of the 20 presets, all 146 gallery models, or a local snapshot — and cherry-pick individual stages from Model B → A in one click.
- **Export Suite + `⌘K` Command Palette + Local Vault:** Generate runnable PyTorch `nn.Module` (`model.py`), Hugging Face `config.json`, SVG/PNG schematics, 2× Retina Spec Cards, and URL-hash shareable blueprints (`#bp=...`). Press **`⌘K` / `Ctrl+K`** anywhere to jump to any of 62 blocks, 146 models, or 8 missions.

---

## 🔬 Real ML Systems Physics

Every metric in the right Telemetry Dock is computed analytically from your equipped blocks and dimensions (`d_model`, `n_layers`, `n_heads`, `n_kv_heads`, `d_ff`, `n_experts`, `top_k`, `kv_lora_rank`, `swa_window`, `hybrid_ratio`, `loop_passes`, `context_length`, `precision`):

- **KV-Cache per Token (BF16):**
  - MHA / GQA / MQA: `2 · L_attn · n_kv_heads · d_head · 2 bytes`
  - MLA: `L_attn · (d_c + d_r) · 2 bytes`
  - Sliding-Window layers cap total KV growth at `min(T, W)` tokens
  - Linear / SSM / Recurrent layers (DeltaNet, KDA, Mamba-2, mLSTM) contribute `0 B/tok` growing KV + fixed `O(1)` matrix state
  - Cross-Layer KV Sharing halves upper-layer KV materialization; Looped Depth multiplies KV across passes
- **Total vs. Active Parameters:** Separates input embeddings (+ optional PLE), exact mixer projection weights (QKV / MLA low-rank / SSM / DeltaNet), dense prefix vs. sparse routed + shared experts (or Latent MoE), norms/mHC, and untied vs. weight-tied LM head + MTP heads.
- **Hardware Fit, Concurrency & Economics:** Computes total VRAM (`weights + KV + activations + recurrent state`) across `FP32 / BF16 / FP8 / INT4`, roof-line arithmetic intensity (`Memory-Bandwidth Bound` vs. `Compute Bound`), estimated H100/M4 Max tok/s, **max concurrent sequences on `1× H100` & `8× H100`**, estimated serving `$/1M` tokens, and Chinchilla H100 GPU-days.

---

## 🏗️ Codebase Architecture

```mermaid
flowchart LR
  A["62 Component Blocks\n(src/data/components.ts)"] --> C["Interactive Canvas\n(BlueprintCanvas.tsx)"]
  B["146 Gallery Models\n(galleryModels.json)"] --> D["Similarity & Pareto\n(similarity.ts)"]
  C --> E["ML Physics Engine\n(physics.ts)"]
  E --> F["Dynamic SVG Schematic\n(SchematicDiagram.tsx)"]
  E --> G["Advisor & 8 Missions\n(diagnostics.ts, challenges.ts)"]
  E --> H["PyTorch / HF / Spec Card\n(codegen.ts, specCardRenderer.ts)"]
  E --> D
```

```text
src/
├── components/
│   ├── BlueprintCanvas.tsx      # 7-stage drop zones, live ΔKV hover previews & geometry sliders
│   ├── ComponentPalette.tsx     # Searchable 62-block library with pointer drag & touch tap
│   ├── SchematicDiagram.tsx     # Dynamic Raschka-style vector SVG blueprint + SVG/PNG export
│   ├── LayerStackStrip.tsx      # Interactive L1..LN layer schedule ribbon (incl. Sandwich Loop)
│   ├── TokenTraceBar.tsx        # 7-step live single-token forward-pass tracer
│   ├── TelemetryDock.tsx        # Live KPIs, 4K->1M KV chart, GPU fit, Advisor & Gallery Radar
│   ├── MissionsView.tsx         # 8 live-evaluated ML systems design missions
│   ├── SimulationLab.tsx        # 16x16 Attention Mask Matrix + Live Tokenizer Sandbox
│   ├── ParetoFrontierChart.tsx  # 146-Model Scale vs. KV-Cache Pareto scatter + adoption bars
│   ├── CompareView.tsx          # Side-by-side benchmark & surgical stage cherry-picking
│   ├── CodeExportView.tsx       # Live PyTorch nn.Module & Hugging Face config.json export
│   ├── SpecCardModal.tsx        # 2x Retina 1200x675 shareable Spec Card PNG studio
│   ├── GalleryModal.tsx         # Filterable 146-model Architecture Gallery explorer
│   └── CommandPalette.tsx       # ⌘K / Ctrl+K instant search across blocks, models & missions
├── data/
│   ├── components.ts            # 62 architectural blocks (formulas, pros/tradeoffs, examples)
│   ├── galleryModels.json       # 146 real open-weight models (Sebastian Raschka Gallery)
│   ├── presets.ts               # 20 landmark presets + 146-model auto-mapper
│   ├── challenges.ts            # 8 design mission evaluators + architectural archetype classifier
│   └── tokenizerSamples.ts      # Live multi-family BPE / SentencePiece segmentation simulator
└── engine/
    ├── physics.ts               # Exact params, KV-cache, concurrency, economics & 7-step trace
    ├── diagnostics.ts           # Real-time compatibility linter & 1-click fix advisor
    ├── similarity.ts            # Live cosine/Jaccard architectural matcher across 146 models
    ├── codegen.ts               # PyTorch nn.Module, HF config.json & URL hash codec
    └── specCardRenderer.ts      # Offscreen Canvas 2D Retina PNG poster renderer
```

---

## 🚀 Quick Start

**Prerequisites:** Node.js `>= 20`

```bash
# 1. Clone the repository
git clone https://github.com/AKMessi/llm-arch.git
cd llm-arch

# 2. Install dependencies
npm install

# 3. Start local dev server
npm run dev
```

Build & preview production bundle:

```bash
npm run build
npm run preview
```

### Keyboard Shortcuts
- **`⌘K` / `Ctrl+K`** — Open Command Palette (search all 62 blocks, 146 models & 8 missions)
- **`Ctrl+Z` / `⌘Z`** — Undo architecture change
- **`Ctrl+Y` / `⌘⇧Z`** — Redo architecture change

---

## 🤝 Contributing

Contributions, bug reports, formula refinements, and new 2026 architecture primitives are very welcome!

Ideas for great PRs:
- Syncing newly released models from [`rasbt/llm-architecture-gallery`](https://github.com/rasbt/llm-architecture-gallery) into `src/data/galleryModels.json`
- Adding new sequence mixers, MoE routing schemes, or quantization formats (e.g., NVFP4 / MXFP4)
- Adding new GPU deployment targets (B200 NVL72, M4 Ultra, AMD MI355X, TPU v6e)
- Designing new ML Systems Design Missions in `src/data/challenges.ts`

---

## 👤 Created By

**Aaryan Kakad**
- Personal Website: [aaryan-kakad.github.io](https://aaryan-kakad.github.io)
- X: [@aaryan_kakad](https://x.com/aaryan_kakad)
- LinkedIn: [linkedin.com/in/aaryankakad](https://linkedin.com/in/aaryankakad)
- GitHub: [@AKMessi](https://github.com/AKMessi)

---

## 📜 Attribution & License

- **Codebase:** Licensed under the **[MIT License](./LICENSE)** (`Copyright (c) 2026 Aaryan Kakad`).
- **Model Catalog Dataset:** `src/data/galleryModels.json` is derived from [**Sebastian Raschka's LLM Architecture Gallery**](https://github.com/rasbt/llm-architecture-gallery) (`models.yml`) under the **Apache License 2.0**. Full attribution and modification notes are preserved in [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).

<div align="center">
  <br />
  <strong>If ARCHITECTON helped you understand modern LLM architectures, consider dropping a ⭐ on the repo!</strong>
  <br /><br />
  <a href="https://llmarch.online"><strong>Try ARCHITECTON live at llmarch.online →</strong></a>
</div>

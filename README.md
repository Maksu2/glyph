# Glyph

![Glyph logo](assets/brand/glyph_logotext.png?raw=true)

**An independent research project exploring efficient, Polish-first language models trained from scratch.**

[Project website](https://glyph.maksu.online/) · [Training results](#training) · [Research roadmap](#research-roadmap)

Glyph investigates how much linguistic competence, factual knowledge and conversational ability can be learned by a small language model under a limited compute budget. The project began with a consumer GPU in a home lab and has grown into an experimental platform for studying data quality, training efficiency, model architecture and post-training.

The objective is not to fine-tune an existing foundation model. Glyph's foundation weights originate from random initialization, and successive generations are trained from scratch or continued from earlier Glyph checkpoints. External models may assist with data preparation, synthetic data generation and evaluation.

## Current generation: Glyph 3

Glyph 3 Base completed pretraining in September 2026. Glyph 3 SFT v1, an experimental instruction-tuned checkpoint, followed in October 2026.

| Metric | Glyph 3 |
|---|---:|
| Unique parameters | 97.65M |
| Training corpus (v2.5.1) | ~1.24B tokens |
| Cumulative pretraining tokens | 1.761B (including Glyph 2) |
| Additional tokens during Glyph 3 | 1.515B |
| Cumulative optimizer steps | 107,460 |
| Additional Glyph 3 optimizer steps | 92,460 |
| Context length | 512 tokens |
| Vocabulary | 16,000 |
| Final v2.5.1 validation loss (cross-entropy per token) | 2.873 |
| GPU for Glyph 3 continued pretraining | AMD Radeon RX 5500 XT, 8 GB |
| Measured training throughput | ~2,890 tokens/s |
| Continued pretraining duration | ~6.1 days |

On the same Wikipedia validation sample, loss decreased from 3.37 (Glyph 2) to 3.06 (Glyph 3 Base). In a separate 250-prompt test, instruction tuning improved response termination from 0% to 99.6%. Neither result establishes factual accuracy or conversational competence. Glyph 3 is a research prototype, not a production assistant.

The [project website](https://glyph.maksu.online/) documents the latest experimental results, architecture, training curves and example generations, including unsuccessful answers. Some implementation notes and historical reports in this repository predate Glyph 3.

## Model history

| | Glyph 1 | Glyph 2 | Glyph 3 |
|---|---:|---:|---:|
| Unique parameters | 19.02M | 97.65M | 97.65M |
| Parameters with tied weights counted twice | 27.21M | 109.94M | 109.94M |
| Transformer layers | 6 | 12 | 12 |
| Hidden size | 512 | 768 | 768 |
| Attention heads | 8 | 12 | 12 |
| Context length | 256 | 512 | 512 |
| Training corpus | 5.13B (legacy) | ~233M (v2.4.2) | ~1.24B (v2.5.1) |
| Tokens processed in pretraining | 1.64B | ~246M | 1.76B (cumulative) |
| Optimizer steps | 200,000 | 15,000 | 107,460 |
| Instruction tuning | SFT v0, 1,500 examples | Smoke experiments | SFT v1, 5,000 examples |

- **Glyph 1 (May 2026):** proof of the complete training pipeline, from tokenization and pretraining to inference and instruction tuning.
- **Glyph 2 (July–August 2026):** a larger model, cleaner data and a 15,000-step checkpoint; part of the training used a Kaggle P100.
- **Glyph 3 (September–October 2026):** continued pretraining from Glyph 2 on a substantially larger and cleaner corpus, followed by instruction tuning.

Glyph 2 and Glyph 3 share the same architecture and tokenizer. Their differences reflect the data and training process rather than an increase in model capacity.

Corpus size describes the available dataset, not the number of tokens seen by the model. The legacy Glyph 1 corpus was larger than the later curated mixtures; Glyph 3 used a smaller but more extensively filtered corpus. Glyph 3's cumulative token and step counts include the preceding Glyph 2 checkpoint.

## Architecture

The existing models are GPT-2-style decoder-only Transformers implemented in PyTorch without relying on Hugging Face Transformers for the model or training loop.

### Glyph 3

| Component | Configuration |
|---|---|
| Transformer blocks | 12 |
| Hidden size | 768 |
| Attention | Causal multi-head attention, 12 heads × 64 dimensions, SDPA |
| Feed-forward network | 768 → 3072 → 768, GELU |
| Normalization | Pre-LayerNorm |
| Positional encoding | Learned positional embeddings |
| Input/output embeddings | Tied |
| Linear layer biases | None |
| Initialization | Normal distribution, standard deviation 0.02; scaled residual initialization |
| Dropout | 0.1 |
| Context length | 512 tokens |
| Vocabulary | 16,000 SentencePiece BPE tokens |

Model definitions live in `model/`; variants and hyperparameters in `config.py`.

### Tokenizer

The three generations share a Polish-oriented SentencePiece BPE vocabulary of 16,000 tokens, with NFKC normalization. Tokenized corpora are stored as `uint16` streams. This shared tokenizer makes comparisons of per-token validation loss between Glyph 2 and Glyph 3 meaningful when the validation data and methodology are identical.

The instruction format uses `<|user|>`, `<|assistant|>` and `<|end|>`. The tokenizer uses a space prefix, averages approximately 3.7–4.0 characters per token in the reported corpus, and has no byte fallback. The reported unknown-token rate is approximately 0.31%.

## Pretraining data

Data quality has been a central focus of the project. Successive corpus rebuilds explored source-specific filtering, document inspection, deduplication and domain balancing.

Glyph 3 uses the v2.5.1 mixture, assembled from FinetextPL-Edu and selected material retained from the Glyph 2 corpus.

| Source | Tokens | Documents | Approximate share |
|---|---:|---:|---:|
| FinetextPL-Edu: educational PDFs | 684.9M | 171,313 | 54.7% |
| FinetextPL-Edu: educational web pages | 445.5M | 257,802 | 35.6% |
| Retained Glyph 2 corpus: Wikipedia, literature, parliamentary text | 120.7M | 83,245 | 9.6% |

The reported source counts total approximately 1.251B tokens across 512,360 documents. The separately reported final training corpus is approximately 1.24B tokens; the source totals should not be read as exact training-split counts.

The FineTextPL-Edu acquisition involved approximately 283 GB of Parquet files. After filtering and deduplication, the final training corpus contained approximately 1.24 billion tokens.

The dataset pipeline follows explicit stages:

```text
download → filter → tokenize/chunk → MinHash dedup → cross-reference → build
```

Historical dataset audits and accepted/rejected document samples are maintained under `data/reports/`.

Three lessons from the earlier experiments:

- **Filtering matters more than raw volume.** A larger corpus is not automatically a better corpus.
- **Inspect actual samples.** Aggregate statistics alone can conceal entire classes of low-quality documents, broken extraction and boilerplate.
- **Deduplication is essential.** Near-duplicate documents waste a limited training budget.

## Training

Glyph 3 continued from the Glyph 2 v2.4.2 checkpoint at step 15,000. Training proceeded through the stable phase of a warmup–stable–decay (WSD) schedule until approximately step 95,525, followed by a planned 12,000-step linear learning-rate decay. The final recorded checkpoint is step 107,460.

With 16,384 tokens per optimizer step, the checkpoint history accounts for 1,760,624,640 cumulative tokens: 245,760,000 in Glyph 2 and 1,514,864,640 in Glyph 3 continued pretraining. These are processed-token counts, not counts of distinct corpus tokens.

| Hyperparameter | Glyph 3 |
|---|---|
| Optimizer | AdamW, β1 = 0.9, β2 = 0.95 |
| Weight decay | 0.1 |
| Stable learning rate | 2 × 10⁻⁴ |
| Decay target | 2 × 10⁻⁵ |
| Microbatch | 4 sequences |
| Gradient accumulation | 8 steps |
| Effective batch | 16,384 tokens |
| Gradient clipping | 1.0 |
| Precision | FP32 |
| Checkpoint interval | 180 steps; last 8 retained and anchors every 9,000 steps |
| Hardware power limit | 80 W (GPU) |

The continued pretraining run used a single RX 5500 XT with 8 GB VRAM, Docker, PyTorch 2.12 nightly and ROCm 7.14 builds for `gfx1012`, a GPU not officially supported by ROCm. The reported throughput was approximately 2,890 tokens/s.

### Domain-level validation

Reported cross-entropy loss on fixed validation samples of 128 blocks of 512 tokens per domain (lower is better):

| Domain | Glyph 2 | Before decay | Glyph 3 |
|---|---:|---:|---:|
| Educational PDFs | 4.22 | 3.04 | **2.87** |
| Educational web pages | 4.04 | 3.14 | **2.97** |
| Wikipedia | 3.37 | 3.28 | **3.06** |
| Parliamentary text | 3.79 | 3.44 | **3.26** |
| Wolne Lektury | 3.79 | 3.87 | **3.67** |
| Novels | 3.99 | 4.11 | **3.92** |

All six domains improved by the end of training relative to Glyph 2. Literature initially regressed during continued pretraining, then recovered during the decay phase. These observations are descriptive; a controlled experiment would be required to isolate the effects of the learning-rate schedule from additional training and the changed corpus.

## Post-training: Glyph 3 SFT v1

The first Glyph 3 instruction-tuning dataset contains 5,000 custom synthetic question–answer pairs generated with Claude Haiku in 20 batches of 250. A validation and review pass corrected 613 examples.

| Setting | Value |
|---|---|
| Training / validation / test | 4,500 / 250 / 250 |
| Epochs | 3 |
| Learning rate | 1 × 10⁻⁵ |
| Microbatch / accumulation | 1 example / 4 steps |
| Effective batch | 4 examples |
| Best checkpoint | Step 2,500 |
| Validation loss | 2.12 |
| Training time | ~16 minutes |

The dataset deliberately includes 2,280 technical definitions, 980 general definitions, 880 factual-refusal examples and 860 examples with data-dependent answers. The loss is computed on assistant-response tokens, with prompt tokens masked. Greedy decoding was used for the reported behavioral evaluation on 250 test prompts (80-token generation cap).

| Behavioral metric | Before SFT | After SFT |
|---|---:|---:|
| Terminates generation | 0% | **99.6%** |
| Repetition loops | 73% | **7.6%** |
| Refusal on factual prompts | 9% | 87% |
| Average response length | 80 tokens (generation limit) | 21 tokens |

These are behavioral metrics, not measurements of factual correctness. The high refusal rate is consistent with the training data's deliberate emphasis on refusals; it is not evidence of reliable uncertainty calibration. The factual-prompt refusal rate describes a subset of prompts, not necessarily all 250 examples. Glyph 3 can produce grammatical Polish and appropriately structured answers while confusing even basic concepts.

## Evaluation and limitations

Base models are evaluated as continuation models; instruction-tuned checkpoints are evaluated separately. Existing evaluation work includes fixed Polish prompts, held-out validation loss, domain-level analysis, qualitative generations and external model-assisted judging.

Current limitations include:

- Unreliable factual recall, including common scientific and technical concepts.
- Repetition, topic drift and weak semantic consistency.
- A short 512-token context and no validated multi-turn conversational capability.
- Over-refusal and uncalibrated confidence.
- No comprehensive safety alignment or production reliability guarantees.

Glyph should not be used for safety-critical applications or relied upon for factual, medical, legal or financial advice. The next research phase will prioritize factual accuracy, natural Polish, grounded comprehension and multi-turn dialogue rather than response formatting alone.

## Research roadmap

The project develops one primary model generation at a time. The following are planned experiments and research objectives, not completed results or commitments to a specific architecture.

### Glyph 3.5 — experimental platform

- Continue from the existing Glyph 3 Base checkpoint, preserving the 97.65M-parameter architecture and tokenizer as a controlled reference.
- Investigate TPU training with JAX/XLA as the primary candidate, BF16, distributed execution and portable checkpointing.
- Benchmark real throughput, memory use, numerical stability and compute efficiency.
- Compare improved natural-data mixtures, AI-assisted quality filtering and project-generated synthetic data at controlled compute budgets.
- Develop an independent Polish evaluation suite covering factual knowledge, language quality, comprehension, dialogue and uncertainty.
- Benchmark against Gemma 3 270M and 1B; explore multi-turn SFT and context extension as separate experiments from the unchanged baseline.

### Glyph 4 — next-generation model

The central research question is how capable a sub-billion-parameter, Polish-first language model can become through architectural innovation, careful data curation and compute-efficient training.

Candidate research directions:

- Dense hybrid sequence modeling, including Gated DeltaNet and gated grouped-query attention.
- Deep-and-narrow architectures, RMSNorm, QK normalization, RoPE and SwiGLU.
- Attention-based residual connections, alternative optimizers such as Muon, and auxiliary multi-token prediction.
- A new Polish–English tokenizer with Polish as the primary language.
- A larger curated corpus of natural text, supplemented with independently generated, traceable synthetic data and verifiable tasks.
- Long-context training, with a target context window of 32,768 tokens, and genuine multi-turn conversation.
- Training from random initialization and measuring performance against small open-weight reference models.

Exact model size, architecture, data mixture and training budget remain open until the Glyph 3.5 experiments and hardware benchmarks are complete. No mixture-of-experts model is currently planned.

TPU infrastructure is being investigated for the next research phase. Access to research compute has not yet been established. The goal is to publicly share the research findings, architecture, training methodology, evaluation results and TPU performance measurements. Any release of model weights or data artifacts will be decided separately, subject to licensing and applicable terms.

## Repository layout

```text
├── train.py            # pretraining, scheduling, checkpointing
├── generate.py         # base model generation
├── finetune.py         # supervised fine-tuning
├── model/              # Transformer implementation
├── config.py           # model and training configurations
├── scripts/            # data pipeline and research utilities
├── eval/               # evaluation prompts and experiments
├── tests/              # regression tests
├── reports/            # historical results and transcripts
├── data/reports/       # historical dataset audits
├── docs/               # research notes and training runbooks
├── MODEL_CARD.md       # historical Glyph-27M model card
└── CHANGELOG.md        # historical project changes
```

Useful starting points: [training runbook](docs/training-runbook.md), [original 100M plan](docs/glyph-100m-plan.md), [dataset reports](data/reports/) and the [project website](https://glyph.maksu.online/) for the latest generation.

## Why Glyph?

A glyph is a written mark. The name originates in the Greek word for a carving or engraved mark, and its Polish equivalent, *glif*, carries the same meaning.

Language model training engraves statistical structure into matrices of weights; tokenization divides text into smaller symbols. A small model is therefore a collection of glyphs learning how to assemble more glyphs. The name reflects the project's central question: how far can the prediction of written symbols develop into useful language competence?

The logo is a pen nib drawn as the letter G.

## Research artifacts

Large checkpoints, token streams and raw corpora are stored separately from Git. This repository contains the historical implementation and experimental records, but some code and documentation predate Glyph 3. The latest reported results are summarized here and on the project website; the complete latest training configuration, logs and checkpoints are not independently reproducible from this repository alone. Dataset and model release decisions are subject to source licenses and applicable terms.

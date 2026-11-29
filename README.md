# Contextual Retrieval Experiments: From Canteen to Flood Prevention

**[English](README.md) | [简体中文](README_CN.md) | [Deutsch](README_DE.md)**

[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> An independent adaptation of [Anthropic’s Contextual Retrieval](https://www.anthropic.com/research/contextual-retrieval) for Chinese-language corpora. This repository records experiments with hybrid search, generated context, a knowledge graph and Cross-Encoder reranking on canteen menus and flood-prevention plans.

---

## 📋 Experiment Phases Overview

This project is divided into **three phases** with **6 comparative experiments**:

| Phase | Dataset | Model Configuration | Experiment Content | Status |
|-------|---------|---------------------|-------------------|--------|
| **Phase 1** | Canteen Menu (Structured Lists) | Gemma3:12B | 3 experiments: Baseline vs CR vs Jieba+KG | ✅ Complete |
| **Phase 2** | Flood Prevention Plans (Government Documents) | Gemma3:12B | 3 experiments: Baseline vs CR vs Deep KG | ✅ Complete |
| **Phase 3** | Flood Prevention Plans (Same) | OneKE-13B + OpenKG | Knowledge Graph Schema Optimization Attempt | ⚠️ Bottleneck |

---

## 🚀 Quick Start

### Environment Setup

```bash
# 1. Clone repository
git clone https://github.com/roclee2692/contextual-retrieval-by-anthropic.git
cd contextual-retrieval-by-anthropic

# 2. Create virtual environment
python -m venv .venv
.venv\Scripts\activate  # Windows
# source .venv/bin/activate  # Linux/Mac

# 3. Install dependencies
pip install -r requirements.txt

# 4. Install Ollama and download models
# Download Ollama: https://ollama.com/download
ollama pull gemma3:12b    # QA model
ollama pull gemma2:2b     # Context generation model (optional)
```

> **Data and reproducibility:** The original flood-prevention and water-resources PDFs are not publicly available. The repository includes scripts and [archived results](results/), but the reported Phase 2 and 3 results cannot be independently reproduced from this checkout. A new corpus is a new experiment: rebuild the baseline and contextual vector/BM25 indexes, build a knowledge graph if testing that variant, and create corpus-specific questions and relevance judgments. Simply placing replacement PDFs in the data folder does not rebuild the indexes or change the archived question sets. See the [data notes](data/README.md).

### Running Experiments

#### Phase 1: Canteen Experiment

Use the [canteen data notes](data/README.md#使用说明) to configure the builder. The runner needs the resulting vector and BM25 indexes; its configured paths and collection must match the build.
```bash
# Step 1: Build database
python -m scripts.create_save_db

# Step 2: Run A/B test
python scripts/test_ab_simple.py
```

#### Phase 2: Flood Prevention Experiment

Historical entry point. This runner opens prebuilt indexes and a persisted knowledge graph; it does not build them.
```bash
# Run complete three-way comparison (Baseline vs CR vs KG)
python scripts/phase2_three_way_comparison.py
```

#### Phase 3: Baseline vs CR Statistical Comparison

Historical entry points. To inspect the expanded 30-question experiment without the original corpus, use the [archived records](results/phase3_enhanced_data.json).
```bash
# Run dual comparison experiment
python scripts/phase3_baseline_vs_cr.py

# Statistical significance analysis
python scripts/analyze_experiment_validity.py
```

---

## 📊 Phase 1: Canteen Menu Experiment (Structured List Data)

> **Goal**: Validate CR performance on **non-natural language structured text**

### Experiment Configuration

| Experiment | Method | Vector Search | BM25 Tokenizer | Context Enhancement | Knowledge Graph |
|------------|--------|---------------|----------------|---------------------|-----------------|
| **Exp 1** | Baseline RAG | ✅ bge-small-zh | ❌ Default English | ❌ | ❌ |
| **Exp 2** | CR Enhanced | ✅ bge-small-zh | ❌ Default English | ✅ CR Prefix | ❌ |
| **Exp 3** | Jieba + KG | ✅ bge-small-zh | ✅ jieba | ❌ | ✅ NetworkX |

### Performance Comparison

| Metric | Exp 1 (Baseline) | Exp 2 (CR) | Exp 3 (Jieba+KG) | Best |
|--------|-----------------|-----------|------------------|------|
| **Avg Response Time** | 12.79s | 13.64s (+6.7%) | **10.13s** ⚡ | **Exp 3** |
| **Price Query Accuracy** | 75% | **100%** ✅ | **100%** ✅ | **Exp 2/3** |
| **Category Query Accuracy** | **100%** ✅ | 83% | 83% | **Exp 1** |
| **Information Completeness** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | **Exp 1/3** |

### 🔍 Core Finding: CR's Double-Edged Sword Effect

#### ✅ CR Success Case (Semantic Disambiguation)
**Q8: Tianjin Baozi Location Query**
- **Baseline**: 0% - Confused with "Hong Kong Kowloon Bao"
- **CR**: **100%** ✅ - Successfully identified correct stall
- **Reason**: CR context prefix eliminated semantic ambiguity

#### ❌ CR Failure Case (Information Loss)
**Q9: Stall Name Query**
- **Baseline**: **100%** ✅ - Listed all noodle windows
- **CR**: **0%** ❌ - Lost stall names during context generation
- **Reason**: LLM summarization compression caused critical detail loss

### 🏆 Phase 1 Ranking

1. 🥇 **Exp 3 (Jieba+KG)** - Fastest, most balanced performance
2. 🥈 **Exp 1 (Baseline)** - Best category accuracy, most complete information
3. 🥉 **Exp 2 (CR)** - Strongest disambiguation, but notable information loss

---

## 📊 Phase 2: Flood Prevention Experiment (Government Document Data)

> **Goal**: Validate Baseline, CR, and KG reasoning capabilities on **vertical domain complex text**
>
> **Model**: Local Gemma3:12B model

### Experiment Configuration

| Experiment | Method | Description |
|------------|--------|-------------|
| **Exp 4** | Baseline (Flood) | Pure Vector+BM25 retrieval (no context enhancement) |
| **Exp 5** | CR Enhanced (Flood) | Context-augmented retrieval |
| **Exp 6** | Deep KG (Flood) | LlamaIndex Knowledge Graph + Graph reasoning |

### Performance Comparison (Scientific Correction 2026/01/24)

**Important Note**: After correcting experimental control group fairness (Baseline and CR both using identical ChromaDB persistence structure and Jieba tokenization parameters):

| Metric | Baseline | CR Enhanced | Knowledge Graph |
|--------|----------|-------------|-----------------|
| **Avg Retrieval Score** | **0.493** | **0.495** | 1000.0* |
| **Interpretation** | Descriptive only | Descriptive only | Framework default; not comparable |

*\*KG score=1000.0 is framework default high score, actual content relevance is low*

### Interpretation

- The mean retriever scores (0.493 and 0.495) are descriptive. Their closeness does not establish equal retrieval quality.
- The tested knowledge-graph setup often returned headings or table-of-contents entries. The default score of 1000 is not a relevance judgment.
- The original documents already contain explicit structure such as sections and clauses. This may help explain why generated context did not consistently help in the archived examples; the experiment does not test that explanation directly.

---

## 📊 Phase 3: Knowledge Graph Optimization Attempt (OneKE + OpenKG)

> **Goal**: Attempt to improve Phase 2's poor KG performance using dedicated knowledge extraction models
>
> **Model**: OneKE-13B (Q4 quantized version)
>
> **Framework**: Based on OpenKG/OpenSPG hard-constraint Schema approach

### Improvement Approach

In Phase 2, we found that using Gemma3:12B for knowledge extraction performed poorly. Phase 3 attempts:

1. **Switch Extraction Model**: From general-purpose LLM (Gemma) to dedicated knowledge extraction model (OneKE-13B)
2. **Hard-Constraint Schema**: Simulate OneKE/OpenSPG instruction extraction mode

**Before (Soft Constraint Prompt)**:
```
[Target Entity Types]
- Reservoir, River
- Organization, Person
```

**After (Hard Constraint Instructions)**:
```
1. Attribute Relations - MUST extract:
   - has_limit_level (flood limit level is) -> (Yangjiaheng Reservoir, has_limit_level, 215.5m)
   - has_capacity (capacity is) -> (Changzhuang Reservoir, has_capacity, 5 million m³)

2. Topology Relations
   - managed_by (managed by...), responsible_for (responsible for...)
```

### ⚠️ Problems Encountered

In actual experiments, we discovered **the following issues with OneKE model**:

| Problem | Description | Impact |
|---------|-------------|--------|
| **Extremely Low Extraction Rate** | 2510 documents only extracted ~200 triplets (expected thousands) | Sparse KG, cannot cover queries |
| **Unstable Output Format** | Model JSON output inconsistent with documentation | Parsing difficulties |
| **Insufficient Domain Adaptation** | OneKE mainly trained on general domains, poor recognition of flood prevention terminology | Entity recognition errors |
| **Hardware Limitations** | 13B model requires Q4 quantization on 8GB VRAM, affecting precision | Quality degradation |

### ❌ Knowledge Graph Elimination Conclusion

> **We did attempt the Knowledge Graph approach, but due to the technical bottlenecks described above, we decided to eliminate this approach in this phase.**

**Reasons for Elimination**:
1. **Insufficient Extraction Quality**: 2510 documents yielded only ~200 triplets, coverage rate below 10%, unable to support effective graph retrieval
2. **Poor ROI**: Even with more debugging effort, without domain-specific fine-tuned models, significant improvement is unlikely
3. **Research Focus Adjustment**: Concentrated limited resources on rigorous statistical validation of Baseline vs CR to ensure reliability of core conclusions

**Potential Future Improvements** (beyond scope of this paper):
- Use extraction models fine-tuned for water conservancy domain
- Adopt human + rule-assisted triplet extraction
- Wait for stronger open-source KG extraction models (e.g., OneKE vertical domain version)

### Phase 3 Alternative: Baseline vs CR Statistical Validation (Enhanced, n=30)

Since the KG approach is temporarily infeasible, we pivoted to more rigorous statistical validation of **Baseline vs CR**.

**Enhancements**:
1. Expanded test questions from n=10 to **n=30** (3 categories, 10 each)
2. Added "**Retrieval Accuracy**" metric (based on keyword hit rate)

```bash
python scripts/phase3_enhanced.py
```

#### Question Category Design

| Category | Count | Description | Tests |
|----------|-------|-------------|-------|
| A-Numerical | 10 | Water levels, capacity values | Exact matching |
| B-Entity | 10 | Responsible persons, management units | Context association |
| C-Process | 10 | Procedures, trigger conditions | Complete paragraphs |

#### Statistical Analysis Results (2026-02-03)

| Metric | Baseline | CR Enhanced | Difference |
|--------|----------|-------------|------------|
| **Sample Size** | n=30 | n=30 | - |
| **Avg Similarity Score** | 0.5145 | 0.5188 | **+0.8%** |
| **Top-1 Retrieval Accuracy (keyword-hit judgement)** | 76.7% (23/30) | 80.0% (24/30) | **+3.3 percentage points** |

**Evaluation protocol and limitation.** “Retrieval Accuracy” in this main table means a keyword-hit judgement on the single Top-1 result for the same 30-question set. The 0.5145/0.5188 values are Retriever scores and are descriptive only; they are not interchangeable with Cross-Encoder scores or sufficient by themselves to establish retrieval quality. The 76.7%/80.0% figures must not be compared with the legacy Top-3 values in the Reranker section below.

#### Results by Category

| Category | Baseline Accuracy | CR Accuracy | Score Diff |
|----------|-------------------|-------------|------------|
| A-Numerical | 80% | **90%** | +0.004 |
| B-Entity | 70% | 70% | +0.002 |
| C-Process | 80% | 80% | +0.006 |

#### Paired Top-1 results

In the [30 matched query records](results/phase3_enhanced_data.json), both methods hit the keyword criterion on 22 queries and both missed it on five. CR turned two baseline misses into hits and one baseline hit into a miss. The difference is one question (23/30 to 24/30), not a demonstrated general improvement. The separate raw retriever score moved up on 19 queries and was unchanged on 11; those movements are not 19 additional correct results. Category breakdowns are descriptive and need confirmation on a larger labeled set.

### Ablation Study: Reranker Legacy Record and Evaluation Limits

To further validate retrieval optimization strategies, we conducted a **2×2 ablation study** introducing a Cross-Encoder Reranker.

**Experiment Design**:
- Factor A: Retrieval method (Baseline vs CR)
- Factor B: Reranker (without vs with)
- Reranker model: `BAAI/bge-reranker-base`
- Test questions: n=30 (3 types, 10 per type)

**DEPRECATED / legacy metric notice.** This section retains an early ablation record for traceability; it is not evidence of a Reranker performance gain.

- Main Phase 3 reports **Top-1 Retrieval Accuracy** from a keyword-hit judgement: Baseline 76.7% (23/30), CR 80.0% (24/30).
- The early ablation reports **Top-3 Keyword Hit Rate** after concatenating retrieved results: 96.7% / 86.7%. It must not be compared with the main Top-1 values.
- Retriever scores (e.g. 0.5145) and Cross-Encoder scores (e.g. 0.9552) come from different scoring functions and scales. Their difference is not a performance improvement, and a paired t-test on them is not valid Reranker evidence.
- A valid reranking experiment must fix the test set, candidate pool, relevance labels, and cutoff, then compare Accuracy@1, Recall@K, MRR, or nDCG@K before and after reranking.

```bash
python scripts/phase3_reranker_ablation.py
```

#### 2×2 Ablation Results Table (Reranker Ablation Design)

|  | Without Reranker | With Reranker | Legacy Top-3 Keyword Hit Rate difference |
|--|------------------|---------------|----------------|
| **Baseline** | 96.7% | 96.7% | +0.0% |
| **CR** | 86.7% | **96.7%** | **+10.0%** |

#### Legacy Score Record (not a performance comparison)

| Method | Score function | Avg Score | Legacy Top-3 Keyword Hit Rate |
|--------|-----------|--------------------|
| Baseline | Retriever score | 0.5145 | 96.7% |
| Baseline + Reranker | Cross-Encoder score | 0.9552 | 96.7% |
| CR Enhanced | Retriever score | 0.5188 | 86.7% |
| CR + Reranker | Cross-Encoder score | 0.9580 | 96.7% |

*Do not interpret 0.5145 → 0.9552 as a gain: the score functions/scales differ. The rate is a legacy Top-3 metric and is not comparable to the main Top-1 protocol.

#### Phase 3 Enhanced Experiment Complete Data (Without Reranker)

For accurate Baseline vs CR comparison, refer to the standard enhanced experiment results:

| Method | Accuracy | Correct Count | Avg Score |
|--------|----------|---------------|-----------|
| Baseline | **76.7%** | 23/30 | 0.5145 |
| **CR** | **80.0%** | 24/30 | 0.5188 |

Under this main Top-1 protocol, CR records a 3.3-percentage-point difference from Baseline (76.7% → 80.0%), with uneven distribution:
- Type A (Numeric queries): 80% → 90% (+10%)
- Type B (Entity queries): 70% → 70% (no change)
- Type C (Process queries): 80% → 80% (no change)

#### Ablation Study Conclusions

1. The legacy run documents that a Cross-Encoder was applied, but does not quantify a reliable Reranker gain.
2. The historical paired t-tests and p-values comparing Retriever and Cross-Encoder scores are deprecated and must not be cited.
3. The 96.7%/86.7% values are legacy Top-3 Keyword Hit Rate, not main-experiment Retrieval Accuracy.
4. Reranker effectiveness remains to be measured under one fixed evaluation protocol with common ranking metrics.

### 🔎 Validation Study: CR Context Quality Analysis

To understand why CR underperforms on this dataset, we conducted case-level deep analysis.

```bash
python scripts/phase3_validation.py
```

#### Problems Discovered

| Problem | Description | Impact |
|---------|-------------|--------|
| **CR context is in English** | Gemma3:12b generated English context for Chinese documents | Semantic matching interference |
| **Context is too generic** | Generated generic descriptions rather than precise context | Failed to enhance retrieval |
| **Document ID mismatch** | Baseline and CR use different UUIDs | Cannot precisely compare same documents |

#### CR Context Example

```
# Baseline version (original)
常庄水库防洪应急预案
1 总  则...

# CR version (with English context prepended)
Frequently Asked Questions about Changzhuang Reservoir Flood Emergency Plan
常庄水库防洪应急预案
1 总  则...
```

#### Conclusion

> The archived examples include generic or noisy generated contexts. They motivate testing whether a reranker helps on the same labeled candidate sets; the historical ablation does not show that it corrects these particular errors.

### 🔮 Future Improvement Directions

1. **Table Structure Parsing**: Use LlamaParse or Unstructured.io to preserve table structure
2. **Dedicated Extraction Models**: Wait for OneKE versions fine-tuned for vertical domains

---

## 🔄 System Pipeline

```mermaid
graph LR
    A[PDF Data] --> B[Text Chunking]
    B --> C{Enable CR?}
    C -->|Yes| D[LLM Generate Context]
    C -->|No| E[Original Chunks]
    D --> F[Concatenate Context + Original]
    E --> G[Embedding Vectorization]
    F --> G
    G --> H[Vector DB ChromaDB]
    
    subgraph Hybrid Retrieval
    B --> I{Enable Jieba?}
    I -->|Yes| J["Chinese Tokenization<br/>(BM25)"]
    I -->|No| K[Default Tokenization]
    J --> L[BM25 Index]
    K --> L
    end

    subgraph "Knowledge Graph (Experimental)"
    B --> M[Entity Extraction]
    M --> N[Graph Construction]
    N --> O[Graph Reasoning Query]
    end
    
    H -.-> P[Final Hybrid Retrieval]
    L -.-> P
    O -.-> P
```

---

## 📁 Directory Structure

```
contextual-retrieval-by-anthropic/
├── README.md / README_CN.md / README_DE.md
├── requirements.txt            # Python dependencies
├── data/                       # Datasets (PDF files)
│   ├── 防洪预案/               # Flood prevention plans (Chinese)
│   └── 水利文件/               # Water resources documents
├── src/                        # Core code
│   ├── contextual_retrieval/   # CR core implementation
│   │   ├── save_vectordb.py    # Vector database construction
│   │   ├── save_bm25.py        # BM25 index
│   │   └── save_contextual_retrieval.py  # CR context generation
│   ├── schema/                 # Knowledge Graph Schema
│   │   └── flood_schema.py     # Flood domain definitions
│   └── db/                     # Database storage (gitignore)
├── scripts/                    # Execution scripts
│   ├── create_save_db.py       # Build database
│   ├── test_ab_simple.py       # Phase 1 A/B test
│   ├── phase2_three_way_comparison.py  # Phase 2 three-way comparison
│   ├── phase3_baseline_vs_cr.py        # Phase 3 dual comparison
│   ├── analyze_experiment_validity.py  # Statistical analysis
│   ├── create_knowledge_graph.py       # Build knowledge graph
│   └── visualize_kg.py         # Knowledge graph visualization
├── results/                    # Experiment results
│   ├── phase3_baseline_vs_cr.md  # Phase 3 report
│   └── *.json / *.txt          # Detailed data
└── docs/                       # Additional documentation
```

---

## Archived reports

- [Canteen comparison](results/archive_old_experiments/summary_table.csv)
- [Exploratory flood-plan comparison](results/PHASE_1_SUMMARY.md) (the archive calls this “Phase 1”; it is not the canteen experiment)
- [Expanded flood evaluation, 30 queries](results/phase3_enhanced_data.json)
- [Historical reranker ablation and limitations](results/phase3_reranker_ablation_report.md)

## 📊 Summary: Core Findings Across Three Phases

| Phase | Data Characteristics | CR Effect | KG Effect | Core Conclusion |
|-------|---------------------|-----------|-----------|-----------------|
| **Phase 1** | Structured Lists (Canteen) | ✅ Strong disambiguation / ❌ Info loss | ✅ Effective | CR is double-edged |
| **Phase 2** | Structured flood plans | Mean scores 0.493 and 0.495 | Often returned headings | No general conclusion from this corpus |
| **Phase 3** | Same as Phase 2 + OneKE | Top-1 keyword hit: Baseline 76.7%, CR 80.0% | ❌ Model capability insufficient | Score tests do not establish a significant retrieval-quality improvement; labelled evaluation is needed |

### What the experiments contribute

1. Examples of both helpful disambiguation and benchmark misses on Chinese-language corpora.
2. Archived results for examining when generated context may help or hurt.
3. A record of the tested knowledge-graph extraction setup and its limitations; these do not establish that other graph methods behave the same way.

---

## 📧 Contact

**Author**: roclee2692  
**GitHub**: [@roclee2692](https://github.com/roclee2692)

**If this project helps you, please give it a ⭐️ Star!**

# 上下文检索 (Contextual Retrieval) 实验：从餐厅到防洪领域

**[English](README.md) | [简体中文](README_CN.md) | [Deutsch](README_DE.md)**

[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> 本项目将 [Anthropic 的 Contextual Retrieval 方法](https://www.anthropic.com/research/contextual-retrieval)应用于中文语料，在餐厅菜单和防洪预案中对比混合检索、生成式上下文、知识图谱及 Cross-Encoder 重排序。

---

## 📋 实验阶段概览

本项目分为**三个阶段**，共包含 **6 组对比实验**：

| 阶段 | 数据集 | 模型配置 | 实验内容 | 状态 |
|------|--------|----------|----------|------|
| **Phase 1** | 餐厅菜单（结构化列表） | Gemma3:12B | 3组实验：Baseline vs CR vs Jieba+KG | ✅ 完成 |
| **Phase 2** | 防洪预案（政府公文） | Gemma3:12B | 3组实验：Baseline vs CR vs Deep KG | ✅ 完成 |
| **Phase 3** | 防洪预案（同上） | OneKE-13B + OpenKG | 知识图谱 Schema 优化尝试 | ⚠️ 遇到瓶颈 |

---

## 🚀 快速开始

### 环境准备

```bash
# 1. 克隆仓库
git clone https://github.com/roclee2692/contextual-retrieval-by-anthropic.git
cd contextual-retrieval-by-anthropic

# 2. 创建虚拟环境
python -m venv .venv
.venv\Scripts\activate  # Windows
# source .venv/bin/activate  # Linux/Mac

# 3. 安装依赖
pip install -r requirements.txt

# 4. 安装 Ollama 并下载模型
# 下载 Ollama: https://ollama.com/download
ollama pull gemma3:12b    # 问答模型
ollama pull gemma2:2b     # 上下文生成模型（可选）
```

> **数据与可复现性：** 原始防洪预案及水利资料未公开。仓库提供代码和[历史结果](results/)，但仅凭公开仓库不能独立复现第 2、3 阶段的原有数值。换用新语料属于新实验：需分别重建基线和上下文增强版本的向量及 BM25 索引；如比较知识图谱，也需重新构建图谱；评测问题和相关性标注必须与新语料匹配。只替换 PDF 不会自动重建索引或替换原题集。详见[数据说明](data/README.md)。

### 运行实验

#### Phase 1: 餐厅实验

按[数据说明](data/README.md#使用说明)配置构建脚本。运行对比前，确认向量索引、BM25 索引和集合名称与构建产物一致。
```bash
# 步骤 1: 构建数据库
python -m scripts.create_save_db

# 步骤 2: 运行 A/B 测试
python scripts/test_ab_simple.py
```

#### Phase 2: 防洪预案实验

以下为历史运行入口；脚本读取预建索引和持久化知识图谱，不会自动构建。
```bash
# 运行完整三组对比 (Baseline vs CR vs KG)
python scripts/phase2_three_way_comparison.py
```

#### Phase 3: Baseline vs CR 统计对比

以下为历史运行入口。无需原始语料即可查看扩展实验的[30 道题逐题记录](results/phase3_enhanced_data.json)。
```bash
# 运行双组对比实验
python scripts/phase3_baseline_vs_cr.py

# 统计显著性分析
python scripts/analyze_experiment_validity.py
```

---

## 📊 Phase 1: 餐厅菜单实验（结构化列表数据）

> **目标**：验证 CR 在**非自然语言的结构化文本**上的表现

### 实验配置

| 实验 | 方法 | 向量检索 | BM25分词 | 上下文增强 | 知识图谱 |
|------|------|---------|----------|-----------|----------|
| **Exp 1** | Baseline RAG | ✅ bge-small-zh | ❌ 默认英文 | ❌ | ❌ |
| **Exp 2** | CR Enhanced | ✅ bge-small-zh | ❌ 默认英文 | ✅ CR前缀 | ❌ |
| **Exp 3** | Jieba + KG | ✅ bge-small-zh | ✅ jieba | ❌ | ✅ NetworkX |

### 性能对比

| 指标 | 实验1 (Baseline) | 实验2 (CR) | 实验3 (结巴+KG) | 最佳 |
|------|-----------------|-----------|----------------|------|
| **平均响应时间** | 12.79秒 | 13.64秒 (+6.7%) | **10.13秒** ⚡ | **实验3** |
| **价格查询准确率** | 75% | **100%** ✅ | **100%** ✅ | **实验2/3** |
| **品类查询准确率** | **100%** ✅ | 83% | 83% | **实验1** |
| **信息完整性** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | **实验1/3** |

### 🔍 核心发现：CR的双刃剑效应

#### ✅ CR成功案例（语义消歧）
**Q8: 天津包子位置查询**
- **Baseline**: 0% - 与"香港九龙包"混淆
- **CR**: **100%** ✅ - 成功识别正确档口
- **原因**: CR上下文前缀消除了语义歧义

#### ❌ CR失败案例（信息丢失）
**Q9: 档口名称查询**
- **Baseline**: **100%** ✅ - 列出所有面条窗口
- **CR**: **0%** ❌ - 上下文生成时丢失档口名称
- **原因**: LLM总结压缩导致关键细节丢失

### 💡 关键洞察

1. **CR不是万能增强**：消歧类查询提升100%，但枚举类查询下降100%
2. **分词是本实验的一项配置差异**：部分变体同时调整了分词和检索方法，不能据此单独估计 jieba 的贡献。
3. **混合检索性能优化**：BM25+向量比纯向量快 **19.9%**

### 🏆 Phase 1 排名

1. 🥇 **实验3 (结巴+KG)** - 速度最快，性能最均衡
2. 🥈 **实验1 (Baseline)** - 品类查询最准确，信息最完整
3. 🥉 **实验2 (CR)** - 消歧能力最强，但信息丢失明显

---

## 📊 Phase 2: 防洪预案实验（政府公文数据）

> **目标**：验证 Baseline、CR 和 KG 在**垂直领域复杂文本**上的推理能力
>
> **模型**：使用本地 Gemma3:12B 模型

### 实验配置

| 实验 | 方法 | 说明 |
|------|------|------|
| **Exp 4** | Baseline (Flood) | 纯向量+BM25检索（无上下文增强） |
| **Exp 5** | CR Enhanced (Flood) | 带上下文增强的检索 |
| **Exp 6** | Deep KG (Flood) | LlamaIndex 知识图谱 + 图推理 |

### 性能对比（科学修正版 2026/01/24）

**重要说明**：在修正了实验对照组的公平性（Baseline 与 CR 均采用相同的 ChromaDB 持久化结构与 Jieba 分词参数）后的结论：

| 指标 | Baseline | CR增强 | Knowledge Graph |
|------|----------|--------|----------------|
| **平均检索得分** | **0.493** | **0.495** | 1000.0* |
| **解读** | 仅作描述 | 仅作描述 | 框架默认值，不可横向比较 |

*\*KG得分=1000.0为框架默认高分，实际内容相关性低*

### 结果解读

- 0.493 与 0.495 是平均检索器分数，接近不代表检索质量相同。
- 本次知识图谱实现常返回目录或标题；1000 是框架默认分数，不代表相关性。
- 原始防洪文档已有章节和条款结构。这可以作为部分案例中额外上下文未带来帮助的一种解释，但实验没有单独检验这一机制。

---

## 📊 Phase 3: 知识图谱优化尝试（OneKE + OpenKG）

> **目标**：尝试使用专用知识抽取模型改进 Phase 2 中 KG 效果不佳的问题
>
> **模型**：OneKE-13B (Q4量化版本)
>
> **框架**：参考 OpenKG/OpenSPG 的硬约束Schema思想

### 改进方案

在 Phase 2 中，我们发现使用 Gemma3:12B 进行知识抽取效果很差。Phase 3 尝试：

1. **更换抽取模型**：从通用 LLM (Gemma) 切换到专用知识抽取模型 (OneKE-13B)
2. **硬约束Schema**：模拟 OneKE/OpenSPG 的指令抽取模式

**改进前（软约束Prompt）**：
```
【目标实体类型】
- 水库 (Reservoir)、河流 (River)
- 机构 (Organization)、人员 (Person)
```

**改进后（硬约束指令）**：
```
1. 属性关系 (Attribute Relations) - 必须提取:
   - has_limit_level (汛限水位是) -> (杨家横水库, has_limit_level, 215.5m)
   - has_capacity (库容是) -> (常庄水库, has_capacity, 500万立方米)

2. 拓扑关系 (Topology Relations)
   - managed_by (由...管理), responsible_for (负责...)
```

### ⚠️ 遇到的问题

在实际实验中，我们发现 **OneKE 模型存在以下问题**：

| 问题 | 描述 | 影响 |
|------|------|------|
| **抽取率极低** | 2510个文档仅抽取出约200个三元组（预期应为数千个） | KG 稀疏，无法覆盖查询 |
| **输出格式不稳定** | 模型输出 JSON 格式与文档描述不一致 | 解析困难 |
| **领域适配不足** | OneKE 主要针对通用领域训练，对防洪专业术语识别差 | 实体识别错误 |
| **硬件限制** | 13B 模型在 8GB 显存下需要 Q4 量化，影响精度 | 质量下降 |

### ❌ 知识图谱淘汰结论

> **我们确实尝试了知识图谱方案，但由于上述技术瓶颈，最终决定在本阶段淘汰该方案。**

**淘汰理由**：
1. **抽取质量不达标**：2510 个文档仅抽取约 200 个三元组，覆盖率不足 10%，无法支撑有效的图检索
2. **投入产出比过低**：即使投入更多调试时间，在无垂直领域微调模型的情况下，效果难以显著改善
3. **研究重心调整**：将有限资源集中在 Baseline vs CR 的严格统计验证上，确保核心结论的可靠性

**后续可能的改进路径**（不在本论文范围内）：
- 使用针对水利领域微调的抽取模型
- 采用人工+规则辅助的三元组抽取方式
- 等待更强的开源 KG 抽取模型（如 OneKE 垂直领域版本）

### Phase 3 替代方案：Baseline vs CR 统计验证 (Enhanced, n=30)

由于 KG 方案暂时不可行，我们转而对 **Baseline vs CR** 进行更严格的统计验证。

**补强措施**：
1. 将测试问题从 n=10 扩展到 **n=30**（三类问题，每类10个）
2. 增加"**检索正确率**"指标（基于关键词命中判断）

```bash
python scripts/phase3_enhanced.py
```

#### 问题分类设计

| 类别 | 数量 | 说明 | 考察能力 |
|------|------|------|----------|
| A-数值属性 | 10 | 水位、库容等数值查询 | 精确匹配 |
| B-实体关系 | 10 | 责任人、管理单位查询 | 上下文关联 |
| C-流程条件 | 10 | 操作步骤、触发条件查询 | 完整段落 |

#### 统计分析结果 (2026-02-03)

| 指标 | Baseline | CR Enhanced | 差异 |
|------|----------|-------------|------|
| **样本量** | n=30 | n=30 | - |
| **平均相似度得分** | 0.5145 | 0.5188 | **+0.8%** |
| **Top-1 Retrieval Accuracy（关键词命中判定）** | 76.7% (23/30) | 80.0% (24/30) | **+3.3 个百分点** |

**评测协议与限制：** 本表“正确率”是同一 30 题集上对单个 Top-1 结果进行关键词命中判定。0.5145/0.5188 为 Retriever 分数，仅作描述性记录；它们不能与 Cross-Encoder 分数互换，也不足以独立证明检索质量。本表的 76.7%/80.0% 不得与下方 Reranker 部分的 legacy Top-3 数值比较。

#### 分类结果

| 类别 | Baseline准确率 | CR准确率 | 得分差异 |
|------|----------------|----------|----------|
| A-数值属性 | 80% | **90%** | +0.004 |
| B-实体关系 | 70% | 70% | +0.002 |
| C-流程条件 | 80% | 80% | +0.006 |

#### 配对 Top-1 结果

对照[同一批 30 道题的逐题记录](results/phase3_enhanced_data.json)，两个方法都满足关键词命中标准的有 22 题，都未命中的有 5 题。加入 CR 后，2 题从未命中变为命中，1 题从命中变为未命中。净差为 1 题（23/30 到 24/30），不能据此推断普遍提升。另有 19 题原始检索器分数上升、11 题持平，这不等于多答对了 19 题。各类别结果仅作描述，仍需用更大的标注集验证。

### 消融实验：Reranker 历史记录与评测限制

**DEPRECATED / 历史指标说明。** 本节保留早期消融记录以便追溯，但不构成 Reranker 性能增益或显著性的证据。详情见 `results/phase3_reranker_ablation_report.md`。

| 评测协议 | 结果 | 可用范围 |
|---|---|---|
| 主实验：单个 Top-1 的关键词命中 | Baseline 76.7% (23/30)，CR 80.0% (24/30) | 主实验内的 Top-1 Retrieval Accuracy 记录 |
| 早期消融：拼接 Top-3 的关键词命中 | 96.7% / 86.7% | **legacy Top-3 Keyword Hit Rate**，不能与主实验横向比较 |

历史分数 `0.5145`（Retriever）和 `0.9552`（Cross-Encoder）来自不同评分函数、不同数值尺度；不得解释为性能提升，也不得对两者直接做配对 t 检验并作为 Reranker 有效性证据。相关旧 p 值和“显著提升”“最有效”等结论均已弃用。

后续 Reranker 实验必须固定测试集、候选集、相关性标注和 cutoff，在重排前后统一使用 Accuracy@1、Recall@K、MRR、nDCG@K 等指标，并仅对同一逐题指标进行统计检验。

### 🔎 验证实验：CR 上下文质量分析

为理解 CR 在本数据集上效果不佳的原因，我们进行了 Case 级别的深入分析。

```bash
python scripts/phase3_validation.py
```

#### 发现的问题

| 问题 | 描述 | 影响 |
|------|------|------|
| **CR 上下文是英文** | Gemma3:12b 生成的上下文是英文，与中文文档不匹配 | 语义匹配干扰 |
| **上下文过于泛化** | 生成的是通用描述而非精准上下文 | 未能有效增强检索 |
| **文档 ID 不一致** | Baseline 和 CR 使用不同的 UUID | 无法精确对比同一文档 |

#### CR 上下文示例

```
# Baseline 版本（原文）
常庄水库防洪应急预案
1 总  则...

# CR 版本（加了英文上下文）
Frequently Asked Questions about Changzhuang Reservoir Flood Emergency Plan
常庄水库防洪应急预案
1 总  则...
```

#### 结论

> 历史案例显示，生成的上下文有时过于笼统或含噪。是否能通过重排序修正这些错误，需要在相同候选集和统一标注下单独验证；早期消融没有证明这一点。

### 🔮 后续改进方向

1. **人工标注验证**：对检索结果进行人工“答案正确性”标注
2. **表格结构化解析**：使用 LlamaParse 或 Unstructured.io 保留表格结构
3. **专用抽取模型**：等待 OneKE 针对垂直领域的微调版本

---

## 🔄 系统流程图

```mermaid
graph LR
    A[PDF 数据] --> B[文本切片]
    B --> C{启用 CR?}
    C -->|是| D[LLM 生成上下文]
    C -->|否| E[原始切片]
    D --> F[拼接上下文 + 原文]
    E --> G[Embedding 向量化]
    F --> G
    G --> H[向量数据库 ChromaDB]
    
    subgraph 混合检索
    B --> I{启用结巴?}
    I -->|是| J["中文分词<br/>(BM25)"]
    I -->|否| K[默认分词]
    J --> L[BM25 索引]
    K --> L
    end

    subgraph "知识图谱 (实验性)"
    B --> M[实体抽取]
    M --> N[图谱构建]
    N --> O[图谱推理查询]
    end
    
    H -.-> P[最终混合检索]
    L -.-> P
    O -.-> P
```

---

## 📁 目录结构

```
contextual-retrieval-by-anthropic/
├── README.md / README_CN.md / README_DE.md
├── requirements.txt            # Python依赖
├── data/                       # 数据集（PDF文件）
│   ├── 防洪预案/               # 防洪预案PDF
│   └── 水利文件/               # 水利相关文件
├── src/                        # 核心代码
│   ├── contextual_retrieval/   # CR核心实现
│   │   ├── save_vectordb.py    # 向量数据库构建
│   │   ├── save_bm25.py        # BM25索引
│   │   └── save_contextual_retrieval.py  # CR上下文生成
│   ├── schema/                 # 知识图谱Schema
│   │   └── flood_schema.py     # 防洪领域定义
│   └── db/                     # 数据库存储（gitignore）
├── scripts/                    # 运行脚本
│   ├── create_save_db.py       # 构建数据库
│   ├── test_ab_simple.py       # Phase 1 A/B测试
│   ├── phase2_three_way_comparison.py  # Phase 2 三组对比
│   ├── phase3_baseline_vs_cr.py        # Phase 3 双组对比
│   ├── analyze_experiment_validity.py  # 统计分析
│   ├── create_knowledge_graph.py       # 构建知识图谱
│   └── visualize_kg.py         # 知识图谱可视化
├── results/                    # 实验结果
│   ├── phase3_baseline_vs_cr.md  # Phase 3 报告
│   └── *.json / *.txt          # 详细数据
└── docs/                       # 其他文档
```

---

## 历史报告索引

- [餐厅对比汇总](results/archive_old_experiments/summary_table.csv)
- [防洪预案探索性对比](results/PHASE_1_SUMMARY.md)（旧报告使用「Phase 1」一名，指的不是餐厅实验）
- [防洪扩展实验：30 道题的逐题数据](results/phase3_enhanced_data.json)
- [重排序历史消融及局限](results/phase3_reranker_ablation_report.md)

## 📊 总结：三个阶段的核心发现

| 阶段 | 数据特点 | CR效果 | KG效果 | 核心结论 |
|------|----------|--------|--------|----------|
| **Phase 1** | 结构化列表（餐厅） | ✅ 消歧强 / ❌ 信息丢失 | ✅ 有效 | CR是双刃剑 |
| **Phase 2** | 结构化防洪文档 | 平均检索器分数 0.493 与 0.495 | 常返回目录或标题 | 单一语料不足以推广结论 |
| **Phase 3** | 同Phase 2 (n=30) | Top-1关键词命中：Baseline 76.7%，CR 80.0% | ❌ 模型能力不足 | 分数检验不构成检索质量显著提升的证据；需标注数据验证 |

### 实验贡献

1. 记录上下文增强在中文语料中的消歧和未命中案例。
2. 保留逐题结果，便于分析生成上下文在哪些情况下可能有助于检索。
3. 说明本次知识图谱抽取配置和观察到的局限，不外推到其他图谱方法。

---

## 📧 联系方式

**作者**：roclee2692  
**GitHub**：[@roclee2692](https://github.com/roclee2692)

**如果本项目对你有帮助，请给一个 ⭐️ Star！**

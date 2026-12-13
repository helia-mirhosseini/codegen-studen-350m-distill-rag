<div align="center">

# CodeGen-350M · Distill + Retrieve

**Small language models. External knowledge. Efficient code generation.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square)
![FAISS](https://img.shields.io/badge/FAISS-HNSW-526D82?style=flat-square)
![Research](https://img.shields.io/badge/Research-Published-287D79?style=flat-square)

[Research paper](#publication) · [Architecture](#architecture) · [Results](#experimental-results) · [Reproducibility](#reproducibility)

| **350M** | **17.1×** | **0.35 → 0.81** |
| :---: | :---: | :---: |
| Student parameters | Teacher-to-student parameter ratio | Mean score on three sample tasks |

</div>

---

## Overview

Large code-generation models can be expensive to deploy. This research investigates whether a compact CodeGen-350M model can improve its code-generation behavior through supervised fine-tuning, knowledge distillation from CodeGen-6B, and retrieval-augmented generation (RAG).

The three stages address complementary problems: syntax and instruction following, alignment with teacher predictions, and access to relevant external code examples. Retrieval adds context without increasing the student model's parameter count.

## Architecture

```mermaid
flowchart TD
    A[Code Alpaca] --> B[Supervised fine-tuning]
    S[CodeGen-350M] --> B
    B --> D[Knowledge distillation]
    T[CodeGen-6B teacher] -->|Soft targets, T = 2| D
    D --> M[Distilled student]
    K[MBPP code examples] --> E[Jina code embeddings]
    E --> F[FAISS HNSW index]
    Q[User programming task] --> R[Query embedding]
    R --> F
    F -->|Top 3 examples| P[Structured prompt]
    Q --> P
    P --> M
    M --> O[Generated Python code]
    classDef model fill:#dce7f1,stroke:#52789a,color:#182c40;
    classDef retrieval fill:#dceee8,stroke:#378477,color:#183d37;
    class B,D,M,T,S model;
    class K,E,F,R,P retrieval;
```

### 01 · Supervised fine-tuning

- Clean instruction–response examples from Code Alpaca.
- Train CodeGen-350M using causal language modeling.
- AdamW, learning rate `2e-5`, 5% warmup and gradient accumulation.

### 02 · Knowledge distillation

- Teacher: CodeGen-6B; student: CodeGen-350M.
- Soft teacher targets with temperature `T = 2.0`.
- KL divergence objective to align output probability distributions.
- No reinforcement learning or reward model.

### 03 · Retrieval-augmented generation

- Knowledge base: cleaned MBPP problem descriptions, function names and reference Python implementations.
- Code embeddings: Jina; vector index: FAISS HNSW.
- Retrieve three relevant examples (`k = 3`) for each query.
- Inject retrieved context into a structured prompt, keeping the original task separate.
- Generate with the trained student at inference time without updating its weights.

## Experimental results

The publication reports the following problem-solving scores on **three illustrative Python tasks**.

| Task | SFT only | SFT + KD | SFT + KD + RAG |
| --- | ---: | ---: | ---: |
| Fibonacci | 0.50 | 0.70 | **1.00** |
| Addition | 0.32 | 0.52 | **0.67** |
| Prime detection | 0.24 | 0.51 | **0.77** |
| **Reported mean** | **0.35** | **0.58** | **0.81** |

```text
Mean problem-solving score (reported)
SFT          ███████               0.35
SFT + KD     ████████████          0.58
SFT + KD+RAG ████████████████      0.81
```

**Distillation:** KL divergence decreased from 63.31 to 59.62 (approximately 5.83%).

**Evaluation methods:** Python AST-based syntax validation, semantic correctness checks and KL divergence. Generation settings were held constant across the evaluated configurations.

> [!IMPORTANT]
> These scores are not full-benchmark pass@1 or accuracy results. MBPP was used as the retrieval knowledge base and as the source of evaluation tasks. A strictly disjoint retrieval corpus and held-out evaluation set should be documented and tested before making broader generalization claims. The parameter ratio is not a measured runtime or memory speedup.

## Reproducibility

| Research configuration | Reported setting |
| --- | --- |
| Environment | Google Colab Pro, NVIDIA A100 |
| Framework | PyTorch, Transformers >= 4.38 |
| Model tooling | PEFT, Accelerate |
| Random seed | 42 |
| Retrieval | Jina code embeddings, FAISS HNSW, top-3 |

Clone the repository to inspect the available implementation:

```bash
git clone https://github.com/helia-mirhosseini/codegen-studen-350m-distill-rag.git
cd codegen-studen-350m-distill-rag
```

The settings above describe the published experiment; a verified one-command reproduction guide and dependency lockfile are planned improvements.

## Engineering roadmap

- [ ] Verify and document installation, checkpoint access and inference commands.
- [ ] Separate retrieval data from held-out test problems and expand evaluation.
- [ ] Report executable-code pass@1, latency and peak memory alongside quality scores.
- [ ] Validate the inference API and add automated tests.
- [ ] Package inference with Docker and add CI.

## Publication

**Performance Enhancement of Small Language Models via Distillation and Retrieval-Augmented Generation**  
Zhila Amini-Sheshdeh and Helia Mirhosseini.  
*Journal of Nonlinear Systems in Electrical Engineering*, vol. 11, no. 2, pp. 73–91. Issue labeled Autumn and Winter 2024.

DOR: `20.1001.1.23223146.1403.11.2.5.3` · [Journal website](http://jnsee.sut.ac.ir)

```bibtex
@article{amini_mirhosseini_codegen,
  title   = {Performance Enhancement of Small Language Models via Distillation and Retrieval-Augmented Generation},
  author  = {Amini-Sheshdeh, Zhila and Mirhosseini, Helia},
  journal = {Journal of Nonlinear Systems in Electrical Engineering},
  volume  = {11},
  number  = {2},
  pages   = {73--91},
  note    = {DOR: 20.1001.1.23223146.1403.11.2.5.3; issue labeled Autumn and Winter 2024}
}
```

---

<div align="center">

Research in efficient AI and practical machine learning · [Helia Mirhosseini](https://github.com/helia-mirhosseini)

</div>

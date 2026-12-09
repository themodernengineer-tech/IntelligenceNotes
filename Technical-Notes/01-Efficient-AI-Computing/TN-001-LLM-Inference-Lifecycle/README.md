
<div align="center">

<img src="https://cdn.simpleicons.org/readthedocs/22D3EE" width="45" alt="IntelligenceNotes"/>

**INTELLIGENCENOTES · TECHNICAL NOTE SERIES**

# TN-001 — Understanding the LLM Inference Lifecycle

### From Tokenization to Prefill and Decode

**Kartik Saroop**  
The Modern Engineer

*Building the systems beneath intelligence.*

</div>

---

## Publication Information

| | |
|---|---|
| **Publication ID** | TN-001 |
| **Author** | Kartik Saroop |
| **Professional Brand** | The Modern Engineer |
| **Research Portfolio** | IntelligenceNotes |
| **Research Area** | Efficient AI Computing & Systems |
| **Associated Research Study** | RS-001 — KV-Cache Memory Scaling in LLM Inference |
| **Publication Type** | Independent Technical Note |
| **Publication Date** | December 2026 |
| **Version** | 1.0 |

---

## Abstract

Even though model weights remain unchanged during standard inference, a trained large language model still requires substantial computational resources and memory to generate responses.

This technical note investigates the fundamental mechanisms involved in the LLM inference lifecycle, including tokenization, embeddings, Transformer attention, autoregressive generation, prefill, decode and Key-Value (KV) caching.

It also examines the different computational characteristics of prefill and decode and demonstrates the relationship between retained sequence length, theoretical KV-cache storage and inference latency through mathematical examples.

The analysis is based on existing research literature, technical documentation and theoretical calculations rather than original experimental benchmarks.

---

## Topics Covered

- Model training and inference
- Tokenization and Byte Pair Encoding
- Token IDs and embedding vectors
- Transformer attention and QKV projections
- Scaled dot-product attention
- Autoregressive token generation
- Prefill and decode phases
- KV-cache mechanics and tensor dimensions
- GPU computational throughput and memory bandwidth
- Inference latency and performance metrics
- Engineering implications and limitations

---

## Quantitative Analysis

| Analysis | Theoretical Result |
|---|---|
| KV-cache storage growth from 2,048 to 2,560 retained tokens | 25% increase |
| Hypothetical QKV-cache storage increase under equal-sized MHA projections | 50% increase |
| End-to-end inference latency for 101 output tokens | 2.5 seconds |
| Average subsequent per-request generation rate | 50 tokens/sec |

These results are based on hypothetical configurations and mathematical calculations, not measured GPU benchmarks.

---

## Full Publication

<div align="center">

[![Read Publication](https://img.shields.io/badge/Read_Publication-PDF-22D3EE?style=for-the-badge&logo=readthedocs&logoColor=black)](TN-001-LLM-Inference-Lifecycle.pdf)
[![Download PDF](https://img.shields.io/badge/Download-PDF-404040?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://raw.githubusercontent.com/themodernengineer-tech/IntelligenceNotes/main/Technical-Notes/01-Efficient-AI-Computing/TN-001-LLM-Inference-Lifecycle/TN-001-LLM-Inference-Lifecycle.pdf)

**TN-001 — Understanding the LLM Inference Lifecycle**

Independent Technical Note · December 2026 · Version 1.0

Kartik Saroop — The Modern Engineer

</div>

---

## Primary Research References

1. Vaswani et al. (2017) — [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
2. Kwon et al. (2023) — [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180)
3. Zhong et al. (2024) — [DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving](https://arxiv.org/abs/2401.09670)

Additional technical documentation and complete references are included in the PDF publication.

---

## Research Context

This technical note establishes the technical foundation for RS-001, which investigates how KV-cache memory scales with context length and batch size in LLM inference.

The publication forms part of my ongoing independent study of efficient AI computing and systems under IntelligenceNotes.

The analysis is theoretical and literature-based. AI-assisted guidance, technical review, manuscript development and editing were used during its preparation. The publication has not undergone formal peer review.

---

<div align="center">

**Kartik Saroop**  
The Modern Engineer

*Building the systems beneath intelligence.*

[IntelligenceNotes](https://github.com/themodernengineer-tech/IntelligenceNotes) · [Main Portfolio](https://github.com/themodernengineer-tech)

</div>

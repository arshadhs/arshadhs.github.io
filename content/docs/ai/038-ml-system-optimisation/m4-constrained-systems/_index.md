---
title: "M4: Constrained Systems"
draft: false
tags: ["ML System Optimisation", "MLSysOps", "Constrained Systems", "Model Compression", "Quantisation", "Pruning", "Edge Deployment", "AI", "ML"]
categories: ["AI", "ML"]
weight: 400
menu:
  main:
    identifier: mlsysops_m4
    parent: mlsysops
bookCollapseSection: true
---

# M4: Constrained Systems

This module considers how to make models practical when memory, compute, latency, and energy are limited. It connects model compression with edge deployment and the trade-offs required to retain useful prediction quality.

Module coverage:

- **Model Optimisation Techniques:** model compression, structured and unstructured pruning, post-training quantisation, and quantisation-aware training.
- **Edge Deployment:** TinyML, TensorFlow Lite, ONNX Runtime, and knowledge distillation.
- **Performance Trade-offs:** accuracy versus latency, model size versus throughput, and energy consumption optimisation.

<!-- Coverage follows _COURSE_MLSysOps_ZG516.pdf, Content Structure on page 3; topic boundaries follow the Learning Plan on pages 6–7. -->

## Learning Objectives

- Compare methods for reducing model size, computation, and memory use.
- Distinguish different quantisation and pruning approaches.
- Explain the role of knowledge distillation and deployment frameworks.
- Evaluate accuracy, latency, throughput, model size, and energy together.

## Pages

| Chapter | Topic | Availability |
|---:|---|---|
| 12 | [Model Compression Foundations]({{< relref "120-model-compression-foundations.md" >}}) | Factorisation, clustering, distillation and deployment calculations |
| 13 | [Quantisation and Edge Intelligence]({{< relref "130-quantisation-and-edge-intelligence.md" >}}) | Introductory definitions |
| 14 | [Pruning and Deep Compression]({{< relref "140-pruning-and-deep-compression.md" >}}) | Pruning methods, a worked CSR example and hardware support |
| 15 | [Optimisation Landscape and Small Language Models]({{< relref "150-optimisation-landscape-and-small-language-models.md" >}}) | Introductory definitions |
| 16 | [Energy-Constrained ML]({{< relref "160-energy-constrained-ml.md" >}}) | Energy per inference, memory traffic and performance trade-offs |

Start with compression foundations for the core methods and worked examples. Use the pruning and energy pages for storage and inference budgets. Quantisation and the optimisation landscape provide introductory overviews.

## Topic Outline

### 12. Model Compression Foundations

- GPU implementation of CNNs
- Quantisation, network pruning, and low-rank factorisation
- Storage, memory, and bandwidth savings
- Lossy and lossless compression
- Weight sharing, HashNet, weight clustering, and encoding
- Huffman and arithmetic coding
- Knowledge distillation: teacher–student models, temperature, soft labels, and cost functions

### 13. Quantisation and Edge Intelligence ☆

- Continued model compression and knowledge distillation
- Edge intelligence case studies
- Uniform and non-uniform quantisation
- Post-training quantisation versus quantisation-aware training
- Reduced precision: 16-bit, 8-bit, binary, and ternary arithmetic
- Effects on forward and backward passes
- Hardware support through vector units, bfloat16, and MCU DSP blocks

### 14. Pruning and Deep Compression

- GPU implementation of CNNs and federated learning
- Unstructured magnitude-based pruning and structured filter/channel pruning
- Iterative and one-shot pruning
- Sparsity ratio, FLOPs reduction, and accuracy drop
- Combining pruning, quantisation, and encoding
- Sparse matrix storage formats

### 15. Optimisation Landscape and Small Language Models

- Continued federated learning
- Generic and specific optimisation approaches
- Algorithm-specific and target-platform-specific optimisation
- ML frameworks, libraries, hardware, and compilers
- Small language models and TensorFlow Lite Micro

### 16. Energy-Constrained ML

- Adapting algorithms to energy and resource constraints
- Prediction accuracy, model size, throughput, and response time
- Energy consumption and performance trade-offs

## How This Module Connects

[M1: Foundations]({{< relref "../m1-foundations/_index.md" >}}) supplies the performance metrics, while [M3: Scale-Out Systems]({{< relref "../m3-scale-out-systems/_index.md" >}}) provides the larger-system context. Here the emphasis shifts towards fitting useful models within tighter resource budgets.

[ML System Optimisation overview]({{< relref "../_index.md" >}})

---
{{< home-link "Home" >}} | {{< section-index >}}

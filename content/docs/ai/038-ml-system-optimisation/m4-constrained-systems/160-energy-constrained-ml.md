---
title: "Energy-Constrained ML"
draft: false
tags: ["MLSysOps", "Energy Efficiency", "TinyML", "AI", "ML"]
categories: ["AI", "ML"]
weight: 1600
menu:
  main:
    identifier: mlsysops_ch160
    parent: mlsysops_m4
---

# Energy-Constrained ML

Energy-constrained ML aims to produce useful predictions within a device's power, battery, memory, and timing limits. This page covers:

- Adapting algorithms to energy and resource constraints
- Accuracy, model size, throughput, and response time
- Energy consumption and performance trade-offs

## 1. Adapting the Workload

- **Energy constraints:** limit how much electrical energy a system can spend over an operation or operating period, such as a battery-powered sensor's daily budget.
- **Resource-aware algorithms:** choose model complexity, precision, sampling frequency, and execution strategy to match available compute and memory.
- **Data reuse and locality:** keep useful values near the processor and avoid repeated transfers. Memory movement can consume substantial energy as well as time.
- **Duty cycling:** performs sensing or inference when needed and lets hardware sleep between operations, reducing active time where the application allows it.

## 2. Performance Measures ☆

- **Prediction accuracy:** how often predictions are correct on a defined dataset; task-specific measures such as recall may also matter.
- **Model size:** the bytes required to store the model. Runtime memory also includes activations, buffers, and other execution state.
- **Throughput:** predictions completed per unit time, such as images per second; batching may improve it while delaying individual requests.
- **Response time:** elapsed time from an input or request to its result, including relevant waiting, transfer, and computation.
- **Power:** the rate of energy use, measured in watts. A low-power device can still consume substantial energy if it runs for a long time.
- **Energy per prediction:** electrical energy used to produce a result, measured in joules; for constant average power, energy equals power multiplied by runtime.

## 3. Understanding Trade-offs

- **Accuracy versus cost:** a smaller or lower-precision model may use fewer resources but change prediction quality; check the application requirements.
- **Speed versus energy:** finishing sooner can save energy, but higher power during execution can offset that saving.
- **Local versus remote computation:** local inference avoids some communication and network delay; cloud execution offers more compute but requires data transfer and connectivity.
- **End-to-end measurement:** include the relevant sensor, memory, communication, and idle costs, rather than measuring only the model's arithmetic.

**Small example:** 2 W for 0.1 s uses **0.2 J**; 0.5 W for 0.8 s uses **0.4 J**. The lower-power option uses more energy per prediction in this comparison.

## 4. Estimate Where the Energy Goes ☆

<!-- Sources: 14_MLSO_Session_14.pptx, slides 27–32, especially slide 28; 15 November 2026 VTTs: Madhusudhanan ~01:39 and Ghosh ~01:21. Worked totals below use the slide's historical per-operation estimates. -->

An inference moves data through several memory levels. Estimate compute and memory energy separately. If memory accesses are counted by level, use the energy per access for that level:

{{% colour "green" %}}
{{< katex display=true >}}
E_{\mathrm{inference}}\approx N_{\mathrm{op}}e_{\mathrm{op}}+
\sum_\ell N_{\mathrm{access},\ell}e_{\mathrm{access},\ell}
{{< /katex >}}
{{% /colour %}}

The terms are counts times joules per event. This model is useful for identifying a dominant cost; it does not include idle power, sensor or radio energy, or runtime overhead unless those are measured separately.

The historical 45 nm figures used in the example are 3.7 pJ per 32-bit floating-point multiply, 5 pJ per 32-bit SRAM read and 640 pJ per 32-bit DRAM read. One such DRAM read costs about **173 times** one multiply in this comparison. These numbers describe a particular technology and access size; they are not specifications for every device.

| Illustrative workload | Compute energy | Read energy | Total |
|---|---:|---:|---:|
| 1 million multiplies and 100,000 DRAM reads | 3.7 μJ | 64 μJ | 67.7 μJ |
| Same multiplies and 100,000 SRAM reads | 3.7 μJ | 0.5 μJ | 4.2 μJ |

The second row assumes all counted reads can be served from SRAM and excludes the cost of filling it. In practice, locality and tiling can reuse inputs, and smaller weights may fit in faster memory. Pruning can reduce arithmetic if kernels exploit the resulting structure. Check both effects on the actual device because decoding, staging data, and other work can offset the savings.

A deployment can compare measured energy per inference with accuracy, peak RAM, and end-to-end latency. For example, a model that fits within a flash budget may still fail its RAM budget because of live activations. See [Model Compression Foundations]({{< relref "120-model-compression-foundations.md" >}}) for an 8 MB memory-budget example.


## References and Further Reading

- [MIT: Eyeriss energy-efficient neural-network accelerator](https://eyeriss.mit.edu/)
- [MIT: reducing data-movement energy in CNNs](https://dspace.mit.edu/entities/publication/f6342515-2b7d-411c-a8ad-a9edb23dd394)
- [Google AI Edge: LiteRT for Microcontrollers](https://developers.google.com/edge/litert/microcontrollers/overview)
- [Google AI Edge: model optimisation](https://developers.google.com/edge/litert/conversion/tensorflow/quantization/model_optimization)

---
{{< home-link "Home" >}} | {{< section-index >}}

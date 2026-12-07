---
layout: post
title: "GPU Vector Search: Quantized IVF, Fused Top-K Kernels, and CPU Reranking"
date: 2026-12-01
category: "CUDA · Vector Search · GPU Systems"
summary: "Memory-bounded ANN search over 10M vectors on one A40: 8/4/1-bit quantized IVF codes on the GPU, exact reranking on the CPU. I built the GPU kernels: 16-byte vectorized scans, a radix select fused into the scan kernel (25× less estimate traffic, 3.8× faster GPU stage), and RaBitQ-style 1-bit codes. 2.9× faster than Faiss SQ4."
description: "EE 451 team project (USC, Oct–Dec 2026). Approximate nearest-neighbor search on DEEP10M where the GPU holds only compressed IVF codes and the CPU reranks candidates with full-precision vectors. My part: the GPU kernels and their performance analysis."
tags: [CUDA C++, ANN Search, IVF, Quantization, RaBitQ, Radix Select, Kernel Fusion, Nsight Compute, Faiss, cuVS, A40 GPU]
---

**Team course project, EE 451 Parallel and Distributed Computation (USC, Oct–Dec 2026).** Three of us built it together: I wrote the **GPU kernels** (index build, compressed scan, top-C selection, 1-bit codes) and their performance analysis; Xinyi Jie built the CPU reranking and the GPU–CPU pipeline; He Sui prepared the datasets and baselines. This page covers my part.

### Results at a glance

| What | Result |
|---|---|
| Dataset / hardware | DEEP10M (10M vectors × 96 dims), one NVIDIA A40 |
| 4-bit vs 8-bit codes | Recall@10 **0.985 vs 0.986** with **half the GPU memory** |
| GPU stage after optimization | **3.8× faster**, 12.5K → 46.9K queries/s |
| Estimate traffic per query | **25× less** (1.25 MB → 51 KB) |
| vs Faiss SQ4 | **2.9× faster** |
| vs cuVS IVF-PQ | **1.2× faster with 34% less memory** at Recall@10 ≥ 0.98 |
| 1-bit (RaBitQ-style) codes | Recall@10 **0.87 → 0.98** after finding why recall was lost |

---

## The problem

Vector search sits behind RAG, agent memory and recommendation. At 10 million vectors the full-precision data no longer fits comfortably in a fixed GPU memory budget, but searching on compressed data loses accuracy. Our design splits the work:

<figure>
  <img src="/assets/img/posts/ann_pipeline.png" alt="GPU compressed search hands candidate IDs to CPU exact reranking">
  <figcaption>The GPU searches a compressed index and returns C candidate IDs per query; the CPU reranks those candidates with the original vectors in host memory and returns the top 10.</figcaption>
</figure>

A query runs in three steps:

1. **Probe (GPU).** One SGEMM gives the distance from every query to every IVF cluster center; a warp top-k keeps the `nprobe` closest clusters.
2. **Estimate and select (GPU).** Estimate the distance to every vector in those clusters from its 8-, 4- or 1-bit code, and keep the best C.
3. **Rerank (CPU).** Exact distances for the C candidates; return the top 10.

Steps 1 and 2 are mine. Step 2 is where nearly all the GPU time goes.

---

## GPU kernels

### Index build

k-means runs on the GPU: each iteration assigns points with the same GEMM + argmin used for probing, then accumulates every point into its center with atomic adds. Each vector is stored as a residual (vector minus its center), encoded at 8, 4 or 1 bit per dimension.

### Scan: one thread block per (query, list)

Each thread block owns one (query, cluster) pair. It first prepares the query for that cluster in shared memory; then each thread takes one vector and estimates its distance from the code.

**Vectorized loads.** The first version read a vector's code one byte at a time: 96 loads for one DEEP10M vector at 8 bits. Reading 16 bytes per load cuts that to 6.

### Top-C: from full sort to a fused radix select

Only C (default 100) of up to ~156K estimates per query are needed, so sorting all of them is wasted work.

- **Radix select.** One block per query finds the C-th smallest estimate 8 bits at a time (four histogram passes in shared memory), keeps the values below it, and sorts only those.
- **Fused into the scan.** The scan block keeps its whole cluster's estimates in shared memory, runs the same radix select there, and writes only its best C. A query's best C are always among its clusters' best C, so a final pass over `nprobe × C` values (6,400 at the defaults) gives the same answer. Most estimates never leave the chip.

<figure class="wide">
  <img src="/assets/img/posts/ann_kernel_fusion.png" alt="Before: estimate and select are separate kernels with 1.25 MB through GPU memory. After: one fused kernel writes 51 KB.">
  <figcaption>Kernel fusion. Before, every estimate is written to GDDR6 and read back by a second kernel (1.25 MB each way per query). After, estimate and select run in one kernel on chip and only each list's best 100 go to memory (51 KB): 25× less traffic.</figcaption>
</figure>

### Why fusion was the lever

Profiling with Nsight Compute showed the unfused scan kernels already streaming at 77–84% of the A40's 696 GB/s peak. They were memory-bound and close to the limit, so the only way to go faster was to **move fewer bytes**. The fused 4-bit kernel uses only about half the bandwidth, but it moves so much less data that it finishes sooner.

<figure class="wide">
  <img src="/assets/img/posts/ann_kernel_throughput.png" alt="Throughput after each optimization: naive 12.5K, vectorized 13.9K, radix select 27.4K, fused 46.9K queries per second">
  <figcaption>GPU-stage throughput on DEEP10M, 4-bit codes, batch 128, with the same Recall@10 (0.985) in every bar. Cumulative: naive 12.5K → vectorized loads 13.9K → radix select 27.4K → fused 46.9K queries/s (3.8×).</figcaption>
</figure>

---

## 1-bit codes: finding where the recall went

At 1 bit per dimension the codes are tiny, but recall fell well below the 8- and 4-bit codes. My first version compared the query's sign bits with the vector's and turned the Hamming distance into an angle, which threw away almost everything about the query. The second version follows RaBitQ:

- **Random rotation** before taking sign bits, which spreads the error evenly across dimensions instead of concentrating it where the data is skewed (average angular error in the 2-D illustration below: 34° → 11°).
- **A finer query.** The query keeps 4 bits per dimension, stored as 4 bit-planes, so every 32 dimensions still cost one AND and one popcount per plane.
- **A per-vector correction factor** that removes the bias of the sign code.
- **Rotate once, not per block.** Since Rᵀ(q − c) = Rᵀq − Rᵀc, the query is rotated once and the centers once at load time, instead of in every thread block.

<figure class="wide">
  <img src="/assets/img/posts/ann_rabitq_rotation.png" alt="RaBitQ rotation lowers 1-bit code error from 34 to 11 degrees and raises recall">
  <figcaption>Left: after random rotation the 1-bit codes sit much closer to the residuals they encode. Right: on SIFT1M at C = 100, 1-bit Recall@10 rises from 0.84 to 0.96; rotating once instead of in every block also raises throughput in most settings.</figcaption>
</figure>

On DEEP10M, the RaBitQ-style codes still stopped at Recall@10 0.87 with C = 100. I traced the remaining loss to the **code's error being larger than the gaps between neighbor distances**: true neighbors get estimated as farther than non-neighbors and fall outside the top C, so the exact rerank never sees them. Because the rerank is exact, the fix is to hand it more candidates: at C = 1,000, 1-bit Recall@10 reaches **0.98**.

---

## Comparison with Faiss and cuVS

At Recall@10 ≥ 0.98, our 4-bit search is **2.9× faster than Faiss SQ4**, and **1.2× faster than cuVS IVF-PQ while using 34% less memory**. Nsight shows why the libraries behave differently: cuVS IVF-PQ is limited by lookup-table compute rather than memory, while our 4-bit scan is memory-bound, which is why cutting bytes moved paid off.

## What didn't work, and limits

- **Fusion doesn't help 1-bit codes everywhere.** At 1 bit the scan itself is cheap, so the per-cluster radix select (four passes over shared memory) becomes the cost. Fused is the right choice for 8- and 4-bit; for 1-bit it depends on the dataset.
- **Merging counter updates within a warp** to reduce atomic contention gave no gain and was removed.
- **Larger C doesn't raise 8/4-bit recall.** The missing neighbors sit in clusters that were never probed, so `nprobe` sets the ceiling, not C.
- The fused kernel needs the largest cluster to fit in shared memory (99 KB); larger settings fall back to the full sort.

## Setup

NVIDIA A40 (48 GB, 696 GB/s) + AMD EPYC 7313 (16 cores) on the USC CARC Discovery cluster, CUDA 12.6. SIFT1M (1M × 128) for development and DEEP10M (10M × 96) for the main results; 10K queries each, IVF with 1,024 / 4,096 lists, `nprobe` 64, C 100, top-10.

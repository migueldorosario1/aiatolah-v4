---
layout: ../../../layouts/PostLayout.astro
title: "Chinese chipmaker powers on AI processor stacking DRAM directly atop compute logic"
date: "2026-12-29"
category: "Chip War"
lang: "en"
excerpt: "New Unigroup subsidiary Zhiaotong powered on the Tiansheng-1 GPGPU in Tianjin, combining two logic dies with up to six vertical DRAM layers to sidestep HBM bottlenecks — though independent benchmarks remain unavailable."
source: "https://www.ocafezinho.com/2026-12-29/empresa-chinesa-liga-chip-de-ia-que-empilha-memoria-sobre-o-calculo/"
canonical_origin: "https://www.ocafezinho.com/2026-12-29/empresa-chinesa-liga-chip-de-ia-que-empilha-memoria-sobre-o-calculo/"
origin_outlet: "O Cafezinho"
wp_origin_id: 336801
alt_pt: "/pt/posts/20261229-empresa-chinesa-liga-chip-ia-empilha-memoria-sobre-calculo"
heroImage: "/hero/cz-336801-empresa-chinesa-liga-chip-de-ia-que-empilha.jpg"
hero_legenda: "Illustration depicting vertical memory layers stacked atop an artificial intelligence chip."
hero_credit: "O Cafezinho (AI-generated illustration)"
---

New Unigroup announced that its semiconductor subsidiary Zhiaotong has successfully powered on a general-purpose graphics processing unit (GPGPU) named Tiansheng-1 in Tianjin that stacks memory layers directly atop compute circuitry. According to the company, the prototype was energized on Wednesday (23) and passed all initial test checks.

Announced on Saturday (26), the design targets what the firm calls the "memory wall" bottleneck rather than merely multiplying raw compute cores.

When a large language model generates text, it repeatedly reads model weights and cached context. If memory bandwidth falls behind, compute units sit idle waiting for data — meaning extra arithmetic horsepower alone cannot unlock speed.

Leading AI GPUs address this challenge through 2.5D packaging, placing compute dies side by side with high-bandwidth memory stacks (HBM3 and HBM4) on a shared interposer. Tiansheng-1 takes the opposite route by stacking memory vertically right onto the logic layer.

According to Zhiaotong, the design runs AI workloads efficiently without relying on HBM.

The powered-on prototype pairs two logic layers with four layers of dynamic random-access memory (DRAM), while the full architecture supports up to six DRAM layers stacked over two logic layers — eight layers in total.

On a single chip, the full architecture targets up to 120 GB of memory capacity, though the firm did not disclose the exact memory configuration of the tested sample.

The company calls its approach 3.5D integration, uniting four heterogeneous chiplet types — compute, memory control, memory, and high-speed interconnect — into one package. Compute and memory-control dies communicate via dense vertical interconnects, while multiple stacked units can be linked horizontally to scale clusters.

According to New Unigroup, equivalent logic die area exceeds 2,500 square millimeters and the chip can be manufactured on relatively mature fabrication nodes — sketching a path forward for Chinese AI hardware that sidesteps both export-restricted HBM memory and cutting-edge lithography.

The company also claims to be the first in the industry to vertically integrate two logic layers with up to six DRAM layers and bring 3D near-memory computing to a general-purpose GPU — assertions that remain corporate claims rather than independently verified industry milestones.

On the software side, unified memory and near-memory computing share a single stack, allowing developers to port models using conventional GPU programming workflows while targeting optimizations at memory-intensive operators to cut data movement during large-model inference.

Everything known so far comes from company announcements and Chinese press reports, with no independent benchmarks, pricing, or mass-production timeline disclosed.

New Unigroup says its next step is accelerating system-level validation and adapting the chip to major AI models; Tiansheng-1 has not yet entered commercial deployment.

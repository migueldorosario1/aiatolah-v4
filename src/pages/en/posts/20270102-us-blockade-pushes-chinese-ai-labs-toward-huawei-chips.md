---
layout: ../../../layouts/PostLayout.astro
title: "US blockade pushes Chinese artificial intelligence labs toward Huawei chips"
date: "2027-01-02"
category: "Chip War"
lang: "en"
excerpt: "Huawei's Ascend 950DT delivers roughly half the HBM memory and 13% of the FP4 performance of Nvidia's GB300, according to MiniMax."
source: "https://www.ocafezinho.com/2027-01-02/bloqueio-dos-eua-empurra-a-ia-chinesa-para-os-chips-da-huawei/"
canonical_origin: "https://www.ocafezinho.com/2027-01-02/bloqueio-dos-eua-empurra-a-ia-chinesa-para-os-chips-da-huawei/"
origin_outlet: "O Cafezinho"
wp_origin_id: 339715
alt_pt: "/pt/posts/20270102-bloqueio-eua-empurra-ia-chinesa-chips-huawei"
heroImage: "/hero/cz-339715-bloqueio-dos-eua-empurra-a-ia-chinesa-para-o.jpg"
hero_legenda: "Nvidia CEO Jensen Huang holds up a hardware component on stage; 2018 archival photo."
hero_credit: "Open Grid Scheduler/Grid Engine/Flickr, 2018 (CC0 1.0)"
---

The United States blockade on artificial intelligence chips is reshaping how Chinese labs build models. Rather than adapting architectures designed for Nvidia, labs have started engineering AI from the ground up for domestically fabricated silicon — a trail blazed in early December 2026 by MiniMax's M4 model built for Huawei's Ascend 950DT and by DeepSeek's software stack bringing V4.1 Flash to Ascend accelerators.

Over recent years, Washington has layered and repeatedly revised export controls to cut China off from advanced chips and chipmaking equipment while trying to balance national security against commercial interests. Nvidia, the top US exporter of AI processors to China, sits at the center of regulations whose sheer complexity and pace of revision now draw comparisons to the US tax code.

Capital from China's tech giants has followed the pivot, with Alibaba, Tencent, and ByteDance redirecting portions of budgets formerly earmarked for Nvidia toward domestic chipmakers.

Homegrown silicon still lags its American counterpart in raw power. According to figures disclosed by MiniMax itself, Huawei's Ascend 950DT offers roughly half the high-bandwidth memory (HBM) capacity and bandwidth of Nvidia's GB300, while FP4 compute performance sits near 13% of the US processor.

MiniMax bridges the gap with two architectural workarounds: one slashes the data volume loaded by the model's attention layers in memory.

The second offloads part of the key-value cache used in long contexts onto SSD drives, prefetching blocks ahead of what the AI needs next.

MiniMax's benchmarks arrived without independent third-party verification. Too few external comparisons exist yet to validate the company's claims, and Chinese silicon does not match Nvidia across every workload.

DeepSeek is keeping both tracks open: DeepInfer, the runtime powering V4.1 Flash, supports both Huawei and Nvidia chips — deepening domestic hardware readiness without abandoning the US platform.

Z.ai stated that testing for GLM-5.3-Flash ran on 100,000 Chinese-made processors from an undisclosed vendor, while Alibaba CEO Eddie Wu said the company is designing its next flagship model directly around in-house chips.

Huawei is answering sanctions with sheer scale. Its Atlas 950 links 524,288 Ascend chips across more than 10,000 optically interconnected racks, compensating through cluster density for per-chip shortfalls.

Still, rewriting software cannot fabricate silicon. Huawei itself acknowledges domestic chip supply remains well short of demand, and SMIC — the foundry manufacturing its processors — has reportedly been running at full capacity.

Remaining workarounds have come under scrutiny too. Chinese firms previously bypassed restrictions by leasing compute inside overseas data centers, an arrangement that did not always violate US rules.

In November 2026, the United States extended licensing requirements to multiple countries, including Singapore, to curb indirect shipments of restricted chips and remote leasing of overseas clusters.

Meanwhile, the US Congress passed legislation mandating tracking mechanisms on designated chips, though the measure had not yet taken effect as of December 28.

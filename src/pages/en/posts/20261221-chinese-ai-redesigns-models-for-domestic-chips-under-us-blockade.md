---
layout: ../../../layouts/PostLayout.astro
title: "Chinese AI labs redesign models for domestic chips under US blockade"
date: "2026-12-21"
category: "Chip War"
lang: "en"
excerpt: "MiniMax and DeepSeek open-source inference tools tailored to Huawei Ascend chips, turning US export controls into a push for software-hardware co-design."
source: "https://www.ocafezinho.com/2026-12-21/ia-chinesa-redesenha-modelos-para-chips-domesticos-sob-o-bloqueio-americano/"
canonical_origin: "https://www.ocafezinho.com/2026-12-21/ia-chinesa-redesenha-modelos-para-chips-domesticos-sob-o-bloqueio-americano/"
origin_outlet: "O Cafezinho"
wp_origin_id: 329871
alt_pt: "/pt/posts/20261221-ia-chinesa-redesenha-modelos-para-chips-domesticos-sob-bloqueio"
heroImage: "/hero/cz-329871-ia-chinesa-redesenha-modelos-para-chips-do.jpg"
hero_legenda: "Huawei Atlas 900 A3 SuperPoD compute node on display at the 2025 World Artificial Intelligence Conference (WAIC) in Shanghai."
hero_credit: "Xuthoria/Wikimedia Commons (CC BY-SA 4.0)"
---

In early December, MiniMax announced that its new M4 model was built to optimize inference on Huawei’s Ascend 950DT processors. Inference is the stage in which an already trained artificial intelligence system generates responses for users.

Headquartered in Shanghai, MiniMax open-sourced its MSA2 attention mechanism and MFlashKV memory management system. According to the company, both tools reduce the need for high-bandwidth memory, a critical component subject to United States export controls.

Those adjustments enabled M4 to run efficiently even though the Ascend chip offers half the memory capacity and bandwidth of Nvidia’s GB300, the company said.

MiniMax also unveiled adaptations of the model for the Zhenwu M890 processor developed by Alibaba. Days earlier, Hangzhou-based DeepSeek had open-sourced DeepInfer, an inference engine tuned to extract maximum performance from Huawei’s Ascend hardware.

Both Chinese firms have started re-engineering how their models use memory and process data from the inside out, working directly around the constraints of domestic semiconductors. The shift goes well beyond porting software to run on local silicon: it redesigns the model architecture itself around domestic chips.

Washington’s blockade has accelerated China’s digital sovereignty push and brought AI labs and chipmakers closer together around homegrown architectures.

Analysts see the back-to-back releases as evidence of a broader strategic shift in how China’s AI industry responds to tighter US sanctions. American restrictions target cutting-edge Nvidia and AMD processors, high-bandwidth memory, and advanced semiconductor manufacturing equipment.

Zhang Yi, founder and chief analyst at consultancy iiMedia Research, said developers have moved beyond simply ensuring their models run on domestic processors. Increasingly, companies are designing model architectures and inference functions around the specific characteristics of homegrown chips.

In Zhang’s view, tighter software-hardware alignment is essential because access to cutting-edge compute infrastructure remains China’s main bottleneck in competing with American rivals.

Huawei has actively pushed that collaboration. At a company forum in December, vice president Zhang Xiwei said Huawei worked closely over the past year with leading AI developers and technology companies to adapt their models to Ascend chips.

Partners cited by Zhang Xiwei include DeepSeek, MiniMax, Moonshot AI, Z.ai, and China Telecom. The roster brings together frontier language-model labs and a major telecom carrier, signaling that adaptation to domestic silicon now reaches across multiple sectors of the Chinese economy.

Support for domestic hardware is widening across the industry. In August, Z.ai launched its GLM-5.3-Flash model and stated that it was served entirely on a cluster of 100,000 domestic chips from an undisclosed manufacturer during large-scale pre-release testing.

Several versions of Alibaba’s open-source Qwen models are supported by vLLM-Ascend, a specialized adaptation of the widely used vLLM framework built to optimize large language model inference on Huawei chips, according to project documentation.

StepFun’s Step-5-Preview and Tencent’s Hy4 models, including the Flash variant, also appeared recently on Huawei Ascend compatibility lists. Being listed confirms only that a software stack can support a model’s architecture, without proving commercial-scale deployment or performance parity with Nvidia.

Looking ahead, Zhang Yi expects ties between Chinese chipmakers and AI laboratories to deepen over the next one to two years. That could create a feedback loop in which technical requirements from AI developers directly shape the design of next-generation domestic processors.

Zhang cautioned, however, that a complete break with the Nvidia ecosystem remains unrealistic in the short term. Domestic processors are likely to gain ground fastest in inference and post-training, workloads that are more tolerant of memory and interconnect limits.

Replacing foreign hardware in massive pre-training runs, which demand vast compute clusters, remains a far tougher hurdle, Zhang noted — a caveat that coexists with visible progress in serving models to end users.

Open-sourcing by MiniMax and DeepSeek amplifies the reach of this effort. By publishing the tools that tailor their models to Ascend chips, both companies make those optimizations available to other developers working on domestic silicon, turning each lab’s engineering work into shared infrastructure for China’s AI industry.

As O Cafezinho notes, Washington gambled that cutting China off from top-tier chips would slow down Chinese artificial intelligence. Instead, the blockade has driven Chinese labs and chipmakers to co-design software and hardware, reducing reliance on Nvidia and strengthening the country’s technological sovereignty.

With reporting from the [South China Morning Post](https://www.scmp.com/tech/tech-war/article/3378811/chinese-ai-developers-tailor-models-domestic-chips-us-curbs-tighten).

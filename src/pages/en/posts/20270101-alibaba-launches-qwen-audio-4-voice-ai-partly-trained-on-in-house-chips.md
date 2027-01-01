---
layout: ../../../layouts/PostLayout.astro
title: "Alibaba launches Qwen-Audio-4 voice AI family partly post-trained on in-house chips"
date: "2027-01-01"
category: "AI Models"
lang: "en"
excerpt: "None of the three models ships with open weights, and real-time voice conversations start at 0.18 yuan ($0.027) per minute via Alibaba's API."
source: "https://www.ocafezinho.com/2027-01-01/alibaba-lanca-a-voz-de-ia-qwen-audio-4-com-parte-do-treino-em-chips-proprios/"
canonical_origin: "https://www.ocafezinho.com/2027-01-01/alibaba-lanca-a-voz-de-ia-qwen-audio-4-com-parte-do-treino-em-chips-proprios/"
origin_outlet: "O Cafezinho"
wp_origin_id: 341184
alt_pt: "/pt/posts/20270101-alibaba-lanca-voz-ia-qwen-audio-4-chips-proprios"
heroImage: "/hero/cz-341184-alibaba-lanca-a-voz-de-ia-qwen-audio-4-com-p.jpg"
hero_legenda: "Aerial view of Alibaba's Binjiang campus in Hangzhou, China; 2021 archival photo."
hero_credit: "Charlie fong/Wikimedia Commons, 2021 (CC BY-SA 4.0)"
---

On Wednesday, December 30, Alibaba launched its Qwen-Audio-4 voice family, completing part of the post-training on in-house silicon and distributing the models exclusively through its API platform, where real-time voice interaction starts at 0.18 yuan ($0.027) per minute.

Access to Qwen-Audio-4 follows a closed model. None of the three releases offers downloadable open weights; usage requires paid API calls running on Alibaba's cloud infrastructure.

Performance claims come with clear attribution: aside from rankings compiled by independent evaluator Artificial Analysis, benchmark figures disclosed for the family derive from Alibaba's own internal testing.

Audio was not the only release. That same day, Alibaba unveiled Qwen-Image-3.5, an image model the company says can sustain more than 100 sequential edits on the same picture without degrading untouched regions.

The image editor accepts up to 10 reference photos per prompt and generates transparent backgrounds natively. Each 1K output image costs $0.012 on the API, plus $0.008 per input image.

On Alibaba Cloud's international price list, each 2K output image runs $0.024. A basic edit with one input photo and one 1K output totals $0.020.

With the maximum of ten reference images, per-call pricing rises to $0.092 — a calculation that matters for studios considering chaining the 100-plus edits Alibaba advertises.

Across 100 rounds, API fees alone reach roughly $2 per finished image, a cost threshold determining whether the tool fits high-volume production pipelines or targeted touch-ups.

The Qwen-Audio-4 lineup comprises three specialized models: one for real-time voice interaction, one for speech synthesis, and a third for speech recognition, covering the full loop from listening to spoken replies.

Qwen-Audio-4-Live listens while speaking rather than separating the two steps, tracking conversational context, vocal tone, and speaker pauses to judge when to interject.

Voice has also turned into a workflow interface for programmers. While the model executes a coding task, developers can create, modify, or cancel programming jobs by speaking aloud without touching the keyboard — acting as mid-flight steering without halting execution.

The speech-synthesis model generates voices across 138 languages and 24 dialects.

In Artificial Analysis's latest rankings, it holds first place in both text-to-speech synthesis and voice cloning — covering both natural spoken delivery and replicating a target speaker's timbre.

The recognition model likewise brings broad coverage. According to Alibaba's announcement, it transcribes 153 languages and separates individual speakers in multi-participant conversations, useful for documenting group meetings.

At the core of the launch sits an infrastructure milestone. Part of the family's post-training — the refinement stage following base pre-training — ran on Zhenwu chips designed by T-Head, Alibaba's semiconductor subsidiary. The share remains partial, and in-house silicon does not yet handle end-to-end training.

Commercialization operates like a utility meter: customers pay strictly for voice compute time on Alibaba's servers rather than licensing software to deploy on their own hardware.

All three models are already live on the Qwen API platform on a variable usage-based basis, with zero upfront fixed commitment, letting developers run small-scale pilots before scaling spend.

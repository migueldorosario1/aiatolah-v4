---
layout: ../../../layouts/PostLayout.astro
title: "Google blocks requests to break encryption in Gemini models"
date: "2026-12-30"
category: "Cybersecurity"
lang: "en"
excerpt: "On December 2, three US government agencies urged faster migration to post-quantum cryptography, an effort backed by Google."
source: "https://www.ocafezinho.com/2026-12-30/google-trava-gemini-carbon-e-neon-contra-quebra-de-criptografia/"
canonical_origin: "https://www.ocafezinho.com/2026-12-30/google-trava-gemini-carbon-e-neon-contra-quebra-de-criptografia/"
origin_outlet: "O Cafezinho"
wp_origin_id: 336105
alt_pt: "/pt/posts/20261230-google-bloqueia-no-gemini-pedidos-para-quebrar-criptografia"
heroImage: "/hero/cz-336105-google-trava-gemini-carbon-e-neon-contra-que.jpg"
hero_legenda: "Entrance to the building housing Google and its DeepMind subsidiary at 6 Pancras Square in London, United Kingdom; 2017 archival photo."
hero_credit: "Gciriani/Wikimedia Commons, 2017 (CC BY-SA 4.0)"
---

Google DeepMind announced on Sunday, December 27, that it has begun blocking requests to break widely used cryptographic systems in its Gemini Carbon and Gemini Neon models. The safeguard targets offensive uses of artificial intelligence while intentionally preserving defensive security work and legitimate research. Two days later, on Tuesday, December 29, the company confirmed to the BBC that an intruder copied code belonging to Gemini 4 Carbon and Gemini 4 Hydrogen on December 24 and 25. According to Google, there is no indication that customer data was accessed.

The security of cryptographic schemes rests on mathematical problems far too slow for any machine to solve — like a lock with far too many combinations to test.

Private communications, financial systems, software updates, and cloud computing services all depend on encryption. A shortcut capable of breaking it collapses protection all at once, from messaging apps to bank accounts.

According to Google DeepMind, the restrictions cover three categories of requests. Alongside breaking widely deployed cryptographic schemes, the filters block prompts aimed at undermining the mathematical hardness assumptions behind ciphers and prompts seeking to collapse computational complexity classes in ways that compromise cryptographic security.

Google's Generative AI Prohibited Use Policy will also be updated to state explicitly that requests designed to weaken the security of known cryptographic systems are not permitted.

The urgency, however, predates Sunday's announcement. On December 2, three US government agencies issued a joint advisory urging rapid migration to post-quantum cryptography.

The statement was signed by the National Security Agency (NSA), the Office of the National Cyber Director (ONCD), and the Cybersecurity and Infrastructure Security Agency (CISA). Google joined seven other technology and AI organizations in committing to support the transition to post-quantum encryption.

According to Google, applying AI to cryptanalysis — the discipline dedicated to finding and exploiting cryptographic flaws — raises the risk of breaking mechanisms in everyday use, while quantum computing compounds the pressure because portions of current encryption may not withstand attacks backed by that level of computing power.

Defensive security work and legitimate academic study remain allowed in Gemini models; the restriction applies to users seeking assistance to breach protections, not to professionals working to uphold them.

Google expects the block to affect only a narrow set of highly specific prompts and pledged to refine its classifiers to minimize false positives — legitimate requests mistakenly refused.

Among permitted activities, Google lists adapting codebases for post-quantum cryptography, performing security audits, studying cryptography and cryptanalysis, and checking mathematical proofs, such as formally verifying the Signal protocol using AlphaProof Code.

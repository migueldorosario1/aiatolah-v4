---
layout: ../../../layouts/PostLayout.astro
title: "Boris Cherny says Claude already writes 100% of Claude Code’s codebase"
date: "2026-12-21"
category: "Agents & Code"
lang: "en"
excerpt: "Anthropic’s Claude Code creator tells Lex Fridman how persistent agents reshaped software engineering and ended traditional coding interviews."
source: "https://www.ocafezinho.com/2026-12-21/boris-cherny-diz-que-claude-ja-escreve-100-do-codigo-do-claude-code/"
canonical_origin: "https://www.ocafezinho.com/2026-12-21/boris-cherny-diz-que-claude-ja-escreve-100-do-codigo-do-claude-code/"
origin_outlet: "O Cafezinho"
wp_origin_id: 329840
alt_pt: "/pt/posts/20261221-boris-cherny-diz-que-claude-ja-escreve-100-codigo-claude-code"
heroImage: "/hero/cz-329840-boris-cherny-diz-que-claude-ja-escreve-100.jpg"
hero_legenda: "Still frame from the Lex Fridman YouTube channel."
hero_credit: "Lex Fridman (YouTube)"
---

Boris Cherny, creator and lead of Claude Code at Anthropic, revealed on the Lex Fridman podcast that Claude has been writing 100% of Claude Code’s own codebase for roughly a year. He made the remarks alongside Katelyn Lesse, who leads engineering for the Claude platform at Anthropic.

Cherny explained that the team had spent time tracing the final 10% of the codebase so they could state accurately that automation had reached 100%. The turning point came with Opus 4.5, when he realized he had not opened his IDE for a month and that Claude’s generated code matched or outperformed his own.

Multiplexing multiple terminal sessions with Claude eventually became fragmented and exhausting, Cherny said, likening it to scrolling through TikTok. “I think we accidentally designed this product experience that feels like TikTok or something. Your attention gets fragmented. It’s like scrolling a feed,” he remarked.

To curb that fragmentation, the team introduced projects — an abstraction layer in which Claude coordinates other Claude instances and pings a human only when intervention is needed. Katelyn Lesse added that interacting with Claude has shifted from a reactive model to a proactive one, where persistent agents reach out to humans when they need approval or input.

Productivity gains have been stark. Cherny claimed that an engineer at Anthropic today accomplishes the work of ten or a hundred engineers from a few years ago, and even more on certain workloads.

He predicted that software built by non-engineers will far outstrip software written by professional programmers, as anyone gains the ability to create custom applications. As an example, he said his wife — who does not code — now sends voice notes to Claude and receives automatic updates to an app he built to control their smart lights.

Lesse explained that intelligence in multi-agent systems comes mainly from spending more tokens productively and keeping context windows separate. Anthropic is building dynamic agent topologies aimed at tackling large, parallelizable tasks.

“I think people are starting to say: you shouldn’t even have to think that hard about what jobs you’re giving your tokens or your agents. You should just be able to say ‘I want this done,’ and Claude should become very good at designing its own workflows,” she said. Cherny noted, however, that throwing more agents at most problems does not improve outcomes unless the workload genuinely parallelizes, such as migrating a codebase from COBOL to Java.

Both guests pointed to Rich Sutton’s essay *The Bitter Lesson*, which argues that general methods leveraging compute win out over hand-crafted heuristics in the long run. Cherny said the Claude Code team keeps a framed copy of the essay hanging beside their desks.

“It’s in a gold wooden frame. I think it’s the single most important thing anyone building AI today should read,” he said. With every jump in model capability, the team strips away parts of Claude Code’s system prompt and tooling, anticipating a future in which Claude Code itself could disappear into a minimal API interface.

On hiring, the pair said Anthropic has eliminated traditional coding interviews. “We got rid of coding interviews and replaced them with showing that you have people who are ‘AGI-pilled’ and have gotten really good at working with models to solve problems. Now we test for that,” they said.

Cherny urged young people to adopt the tools rather than ignore the technological shift. He compared software automation to Gutenberg’s printing press, arguing that broadening who can build software could spark a new Renaissance and a new Industrial Revolution.

“What we’re doing now is the beginning of a process where the whole world is starting to wake up because people can build software for the first time. It’s no longer a small group of scribes, or programmers, building software,” he said. Cherny also outlined Anthropic’s defense-in-depth approach against prompt injection, combining model alignment, real-time safety classifiers, infrastructure isolation, and monitoring with kill switches.

In prompt-injection evaluations against leading models, including Anthropic’s, success rates are now virtually zero, he claimed. Lesse emphasized that intelligence is grown rather than engineered, and that bigger problems will always emerge. Lex Fridman guided the discussion by highlighting the engineers behind AI systems and examining how automation is transforming coding, labor, and human purpose.

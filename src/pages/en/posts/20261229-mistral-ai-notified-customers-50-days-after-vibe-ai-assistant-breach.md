---
layout: ../../../layouts/PostLayout.astro
title: "Mistral AI waited 50 days to notify customers after breach in Vibe AI assistant"
date: "2026-12-29"
category: "AI Security"
lang: "en"
excerpt: "Mistral AI emailed affected users on Christmas Eve about a November 3–4 intrusion into Vibe Code and Vibe Work sandboxes, admitting it cannot determine which API keys or GitHub project files were copied."
source: "https://www.ocafezinho.com/2026-12-29/mistral-ai-avisou-clientes-50-dias-apos-invasao-em-assistente-de-ia/"
canonical_origin: "https://www.ocafezinho.com/2026-12-29/mistral-ai-avisou-clientes-50-dias-apos-invasao-em-assistente-de-ia/"
origin_outlet: "O Cafezinho"
wp_origin_id: 337034
alt_pt: "/pt/posts/20261229-mistral-ai-avisou-clientes-50-dias-apos-invasao-assistente-ia"
heroImage: "/hero/cz-337034-mistral-ai-avisou-clientes-50-dias-apos-inva.jpg"
hero_legenda: "Illustration depicting a belated security notice delivered to a startled developer."
hero_credit: "O Cafezinho (AI-generated illustration)"
---

Mistral AI notified customers on Thursday, December 24, 2026 that an unidentified third party had gained unauthorized access to workspaces inside Vibe — its AI assistant formerly known as Le Chat until May 2026. The email notice reached affected users on Christmas Eve, 50 days after the intrusion occurred on November 3 and 4, 2026.

The gap between the breach and the disclosure quickly became part of the risk: for seven weeks, any secrets extracted during the intrusion remained potentially live without owners knowing, while the forensic window to trace attacker activity steadily shrank.

The targets were sandboxes — temporary cloud environments spun up whenever Vibe fixes code or processes documents and destroyed once a task ends. Teardown deletes session files, but it does not revoke any password or API key an intruder copied while the sandbox was active.

Mistral AI characterized the incident as limited in scope, telling customers a "limited number" of environments representing "a very small portion of our infrastructure" were affected and stating that unauthorized access "was contained within a few hours."

According to the company, stolen system identifiers have been revoked, affected environments deactivated, and an independent investigation launched alongside relevant authorities.

In Mistral's account, only sandboxes active during the attack window were exposed; sessions created before or after November 3–4 were unaffected, as was data shared with the assistant after November 4.

The true scale of the incident remains unknown. Mistral AI has not disclosed how many customers were impacted, who carried out the intrusion, or how the attacker broke in.

In its email, the company admitted it cannot determine what each sandbox contained or "what was actually copied."

Potential exposure depends on what each user fed into Vibe, ranging from source code pulled from GitHub repositories, uploaded documents, and session histories to passwords, API keys, and access tokens.

Affected environments supported Vibe Code, the assistant's coding mode, and Vibe Work, according to Mistral AI.

The GitHub link warrants particular scrutiny: under Vibe Code's documentation, each sandbox holds read-and-write access to user-selected repositories via the customer's access token.

Nothing public proves the intruder captured those tokens, yet the possibility alone leaves connected repositories under a cloud.

Public confirmation of the breach arrived only on Sunday, December 27, 2026 — three days after the initial customer emails. Mistral AI has neither disclosed when it first discovered the intrusion nor explained the delay before issuing a public warning.

Discovery timing carries legal weight in Europe: under GDPR, when personal data is compromised and poses risks to individuals, companies generally have 72 hours from becoming reasonably certain of a breach to notify France's data protection regulator, CNIL, and must alert victims without undue delay when risks are high.

Mistral AI says it contacted all affected customers directly, advising them "as a precaution" to "revoke and replace any identifier or secret that may have been stored in the affected environment" and monitor accounts for unusual activity.

In practice, API keys top the triage list as prime targets for attackers, while users who uploaded corporate files are advised to alert internal IT security teams.

Web users of Vibe Code should audit project commits and changes made since November 3 — using GitHub's security log, which retains only 90 days of history.

Two low-cost safeguards stand out: revoking Mistral AI's app authorization inside GitHub settings and replacing production credentials with scoped test tokens.

The earliest audit clues in GitHub's 90-day log will begin expiring in early February.

---
layout: ../../../layouts/PostLayout.astro
title: "AI agents uncover 26-year-old glibc flaw granting root access on Linux machines"
date: "2027-01-01"
category: "Cybersecurity"
lang: "en"
excerpt: "The bug was patched on December 8 and requires local command execution — it does not allow remote entry."
source: "https://www.ocafezinho.com/2027-01-01/agentes-de-ia-acham-falha-de-26-anos-que-da-acesso-de-administrador-a-maquinas-linux/"
canonical_origin: "https://www.ocafezinho.com/2027-01-01/agentes-de-ia-acham-falha-de-26-anos-que-da-acesso-de-administrador-a-maquinas-linux/"
origin_outlet: "O Cafezinho"
wp_origin_id: 339709
alt_pt: "/pt/posts/20270101-agentes-ia-acham-falha-26-anos-acesso-root-linux"
heroImage: "/hero/cz-339709-agentes-de-ia-acham-falha-de-26-anos-que-da.jpg"
hero_legenda: "Ubuntu 4.10 sleeve and CD; 2014 archival photo."
hero_credit: "Mgerard/Wikimedia Commons, 2014 (CC BY-SA 3.0)"
---

Artificial intelligence agents built by vulnerability-remediation startup Wakefield gained administrator privileges on a Debian 12 machine by exploiting a 26-year-old flaw in glibc, the core C library underlying nearly every Linux program. Achieving full takeover took roughly two hours, and the company says it reproduced the exploit on Ubuntu, Red Hat, Fedora, Amazon Linux, and Arch.

The practical fix is straightforward: install routine system updates across affected distributions. On shared multi-user servers, a single compromised local account could otherwise hand over control of the entire machine.

The exploit carries clear boundaries. It does not permit remote intrusion; an attacker must already be able to execute commands on the target host.

The glibc maintainers received the report on November 11 and published a patch on December 8 for the vulnerability, tracked as CVE-2026-136270. Applying standard security updates closes the hole on supported releases, whereas end-of-life versions remain unpatched.

The flaw traces back to August 1999, when glibc added an environment variable called OUTPUT_CHARSET to control message character encoding. Because the "su" utility — used to switch user accounts — runs with elevated administrator privileges even when invoked by ordinary users, it is supposed to strip potentially dangerous environment variables.

In September 2000, maintainers compiled the list of variables to sanitize before running privileged binaries, inadvertently omitting OUTPUT_CHARSET. The first affected version shipped in November 2000.

For two decades, that oversight stayed hard to turn into a working exploit. In 2020, two code changes caused glibc to keep a temporary in-memory copy of the user-requested encoding string, giving attackers a foothold to inject their own instructions — sometimes right after an error message.

As execution continued, "su" ran those instructions with root privileges. Older releases predating the 2020 changes cannot be exploited with this technique even though the original omission existed.

The discovery stemmed from a routine fuzzing test examining how glibc handles error messages. The AI agents passed an invalid option to "su" while requesting German output in an obsolete encoding called UTF-7.

Instead of returning a clean error string, the binary spat back unexpected characters that should never have appeared.

Nor is "su" the sole entry point. Depending on the Linux distribution, the same technique can pass through other privileged utilities such as "sudo," widening the attack surface.

Wakefield has withheld the exploit code itself, though its technical write-up provides enough precision for skilled researchers to reconstruct it.

The startup says its AI agents developed the working exploit for just a few cents in compute.

More than three weeks after the patch shipped, Wakefield estimates most deployed Linux systems remain vulnerable because fixes protect hosts only once administrators actually install them.

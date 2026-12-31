---
layout: ../../../layouts/PostLayout.astro
title: "Samsung tests digital seal that flags photo and audio tampering on Galaxy phones"
date: "2026-12-31"
category: "Cybersecurity"
lang: "en"
excerpt: "The feature was also tested with Gen Video, which turns photos into short clips: the output kept the image's origin record while adding a separate AI generation tag."
source: "https://www.ocafezinho.com/2026-12-31/samsung-testa-selo-que-revela-adulteracao-de-fotos-e-audios-no-galaxy/"
canonical_origin: "https://www.ocafezinho.com/2026-12-31/samsung-testa-selo-que-revela-adulteracao-de-fotos-e-audios-no-galaxy/"
origin_outlet: "O Cafezinho"
wp_origin_id: 339073
alt_pt: "/pt/posts/20261231-samsung-testa-selo-revela-adulteracao-fotos-audios-galaxy"
heroImage: "/hero/cz-339073-samsung-testa-selo-que-revela-adulteracao-de.jpg"
hero_legenda: "Samsung Galaxy A40 (SM-A405FN; left) and Samsung Galaxy A15 (SM-A155F; right); 2024 archival photo."
hero_credit: "PantheraLeo1359531/Wikimedia Commons, 2024 (CC BY 4.0)"
---

Samsung is testing a digital seal that records file provenance and flags tampering in photos and audio recordings captured on Galaxy smartphones. The tool surfaced in the beta build of One UI 9.5, the manufacturer's upcoming Android interface update.

Tech outlet SamMobile managed to enable the feature on a Galaxy S26 Ultra, with two tests published on December 28, 2026, showing the tool running on the device.

For now, Content Credentials cover only images edited using Samsung's on-device AI tools. The company plans to extend cryptographic signing to every photo taken by the camera and every recording made in Voice Recorder.

Each file carries a signed edit history detailing its origin and subsequent modifications, allowing users to inspect the exact phone model used along with the capture date and timestamp.

Any later edit inside Samsung's Gallery app is logged as a new entry even when no artificial intelligence is involved. Third-party apps only leave a trail if they support the standard, as Adobe's software suite already does.

In audio recordings, the file logs which app captured the sound and when the recording occurred. Much of that information already sits inside conventional file metadata, with the major weakness that standard metadata can be altered easily without leaving a trace.

What changes here is a cryptographic signature capable of revealing edits made after original creation. Behind the mechanism sits C2PA, an open technical standard that seals provenance and edit logs directly inside the media file.

The logic resembles a tamper-evident seal on medicine packaging: it does not guarantee content quality, yet exposes whether anyone opened or altered the file after it left the source.

Testers put the system up against Samsung's own AI features. A clip generated through Gen Video — a hidden One UI 9.5 feature that turns still photos into short videos — preserved the original image provenance while appending a separate entry flagging artificial intelligence use.

The technology could help spot manipulated media amid the spread of deepfakes depicting fabricated faces and voices. Still, the feature certifies recording provenance rather than vocal authenticity: using Voice Recorder to capture an AI-cloned voice played from another device still generates a valid capture record.

Samsung has not yet officially announced the tool. Across the industry, One UI 9.5 is expected to debut alongside the Galaxy S27 lineup slated for the first quarter of 2027.

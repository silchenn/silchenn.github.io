---
layout: archive
title: ""
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Summary
======
Aspiring blue-team security analyst focused on detection engineering, digital forensics and infrastructure defense, with a particular interest in the financial and healthcare sectors. Based in Southeast Asia, I'm motivated by the scam and fraud ecosystem I see around me and by the rise in attacks on hospitals and other public infrastructure. I built [Scam Hunter](/portfolio/scam-hunter/) to flag the fake links, crypto wallets and human-trafficking job ads common in the region. I'm also hands-on with real malware C2 traffic analysis, Python-based detection tooling and live network monitoring ([Vela](/portfolio/vela/)).

Education
======
* **B.A.**, University of Michigan (Ann Arbor)

Cybersecurity Learning Plan
======
* **Foundations:** preparing for the **CCNA** (networking) and practicing Linux hands-on.
* **Detection engineering & threat intel (hands-on):** malware traffic analysis / C2 detection, threat-intel / scam-indicator enrichment and live network monitoring — see **Hands-On Evidence** below. Real, git-tracked tools; next steps are real-sample data for the anti-scam classifier, a Sigma-rule layer, and Vela's first working detection rules.
* **Digital forensics & incident response (starting):** forensics fundamentals and blue-team investigation labs (TryHackMe, CyberDefenders), building toward written case studies; CompTIA Security+ then a blue-team / DFIR credential.


Hands-On Evidence
======
* **[Malware Traffic Analysis](/portfolio/malware-traffic-analysis/) — C2 beacon & fan-out detection:** Parsed real C2 malware pcaps (NetSupport RAT, FormBook) with Python/scapy into structured flow data, then wrote statistically robust (median/CV-based) beacon and fan-out detection scripts — validated against real infection samples, git-tracked with each fix documented. The most concrete cybersecurity evidence on this CV so far. Honest label: active, in-progress practice, not finished expertise.
* **[Scam Hunter](/portfolio/scam-hunter/) — scam link, wallet & fake-job-ad detection:** One Python detection core scoring URLs (brand-impersonation/typosquat heuristics, RDAP domain age, URLhaus, Google Safe Browsing), phone numbers, and TRON USDT wallets (Base58Check + on-chain Tether blacklist), plus a trilingual (zh/en/vi) rule + TF-IDF detector for scam-compound recruitment ads; served via CLI, Telegram bot and FastAPI web UI, 48 pytest tests. Honest label: beginner-level practice project, not deployed; classifier evaluated only on a small self-built synthetic set (real-sample evaluation pipeline built, real data still being collected).
* **[Vela](/portfolio/vela/) — visual network monitor:** Python/Scapy capture aggregated into flows every 200 ms, external peers named via DNS answers, TLS SNI and an offline ASN database, pushed over a LAN-only, token-authenticated WebSocket to a Three.js view; 15 unit tests. Started as a CCNA study aid. Honest label: six ATT&CK-mapped detection rules are designed but not implemented yet, and capture covers only the local machine.
* **Adidas (Logistics Automation Specialist, Intern):** Built a live Power Automate + Power BI pipeline replacing a manual, error-prone Excel workflow across supplier/factory/logistics teams — real delivery inside an enterprise environment.
* **Product-building background:** Shipped end-to-end software (web PWA and native iOS) using AI-assisted development — kept as personal projects going forward, not resume-line evidence for the cybersecurity pivot.
* **Languages:** Native bilingual (Mandarin Chinese / English).



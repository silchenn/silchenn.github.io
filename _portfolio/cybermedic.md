---
title: "CyberMedic: 3D Hospital Network Defense Simulator"
excerpt: "A browser-based 3D training simulator for healthcare cybersecurity students — walk a fictional hospital's network floor by floor, inspect every device, practise in simulated Cisco / firewall / Linux / SIEM command lines, and defend the hospital through scored ransomware and Evil Twin drills."
collection: portfolio
order: 3
header:
  teaser: "cybermedic/scenario-en.png"
---

🔗 **Live Demo:** [https://silchenn.github.io/cybermedic/](https://silchenn.github.io/cybermedic/) · **Source:** [github.com/silchenn/cybermedic](https://github.com/silchenn/cybermedic)

> **Status note:** This is an MVP educational simulation. The hospital, devices, IPs (RFC 5737 documentation ranges), people and incidents are all fictional, and the command lines are simplified emulations that may differ from real vendor syntax. Two attack/defense drills are built so far.
>
> **AI-assisted:** this project was built with AI assistance — AI coding assistants were used throughout development.

**Objective:** Hospitals are some of the most attacked — and least forgiving — networks there are: a bad firewall rule can stop nurses from opening patient records. CyberMedic gives students of infrastructure and healthcare security a safe place to learn how a hospital network actually fits together, and to practise defending it one command at a time, where every mistake has visible consequences but no real patients are at risk.

![CyberMedic attack/defense drill](/images/cybermedic/scenario-en.png)

### What you can do
* **Walk the hospital in 3D:** four levels (B1 data center, 1F lobby/ER, 2F ward, 3F imaging/lab) plus the Internet edge, 29 devices, an exploded-floor view and per-floor filtering.
* **Watch real hospital traffic:** animated packets for 17 flows — EHR over HTTPS, DNS, DHCP relay, Kerberos, HL7 from infusion pumps and monitors, DICOM from CT to PACS, CAPWAP, syslog, guest PAT, DMZ → EHR API calls — routed over the actual topology.
* **Inspect any device:** risk score, findings, remediations and existing controls; physical ports, logical flows and same-VLAN peers; room location on a 2D floor plan.
* **Type real-feeling commands:** Cisco-IOS-style switches and routers (with abbreviations like `sh ip int br`), a wireless LAN controller, an ASA-style firewall, Linux, Windows / PowerShell / AD, embedded IoT shells and a SIEM query console. Commands change the simulated network: shutting a port really cuts the link, and an ACL really blocks traffic.
* **Learn the theory in place:** 21 knowledge-base topics — the CCNA core (OSI, subnetting, VLANs, STP, OSPF, NAT, ACLs…), wireless security, AAA / 802.1X, firewalls and DMZs, IoMT segmentation, ransomware incident response, HL7 / FHIR and DICOM / PACS. Each topic highlights the related devices in 3D and comes with one-click hands-on commands.

### The drills
* **Ransomware at 3 AM** — six steps following the NIST SP 800-61 incident-response flow.
* **Evil Twin in the lobby** — six steps against a rogue access point impersonating the hospital Wi-Fi.

Each drill has a scored timer, progressive hints, learning cards after every step, MITRE ATT&CK mapping and a debrief. Steps are checked against the simulated network *state*, not a fixed command list, so any valid approach passes — and risky moves, like an ACL that would cut every nurse off the EHR, trigger a warning.

![CyberMedic knowledge base](/images/cybermedic/learn-en.png)

### Why I built it
It sits where my two current threads meet: the networking I'm studying for the CCNA, and my interest in defending healthcare infrastructure as attacks on hospitals keep rising. Building the simulator forced me to model a hospital network end to end — zones, VLANs, routing, segmentation of medical devices — and to think through what a defender should actually do, step by step, during an incident.

### Honest limits
* Simulation, not real equipment: the CLIs cover a practical subset of commands and simplify vendor syntax.
* Two drills so far; more are planned (DNS-tunnelling exfiltration, ARP-spoofing MITM, a compromised vendor VPN, a medical-device firmware attack, a DDoS on the patient portal).
* No saved progress yet; everything runs client-side in the browser.

### Tech Stack
* **Frontend:** React 18, TypeScript, Three.js via React Three Fiber + drei, Zustand, Vite
* **Simulation:** topology model with BFS path-finding, reachability / segmentation / ACL model behind `ping` and `traceroute`, per-device CLI emulators, state-checked scenario engine
* **Quality:** headless smoke test that plays both drills end to end plus CLI checks (44 checks), run in CI before each deploy
* **Hosting:** static build on GitHub Pages via GitHub Actions, fully bilingual (English / Chinese)
* **Development:** AI-assisted (AI coding assistants used throughout)

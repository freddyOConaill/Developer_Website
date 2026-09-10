---
title: "Homelab / Raspberry Pi Server"
summary: "Recursive DNS resolver, ad-blocking sinkhole, and self-hosted VPN gateway running on a Raspberry Pi."
stack: ["Linux", "Unbound", "Python", "SQLite", "Flask", "VPN"]
featured: true
order: 2
---

Built a recursive DNS resolver and ad-blocking sinkhole on a Raspberry Pi using Unbound, blocking ~99,000 known ad/tracking domains while logging live query data through a Python pipeline into SQLite, visualized via a self-built Flask dashboard.

Configured a self-hosted VPN gateway on a Raspberry Pi for secure remote network access, including client authentication and basic network hardening.

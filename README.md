# Sevban Dönmez

**Senior Cyber Security Consultant at PwC** · **Offensive Security & Vulnerability Researcher**

[Website](https://jankesec.com) · [Contact](https://jankesec.com/contact/) · [CVEs & disclosures](https://jankesec.com/cves/)

I build open-source offensive security and vulnerability research tooling. Over 5+ years of corporate consulting and 14+ years of hands-on offensive security work, I have delivered 400+ enterprise penetration tests and adversary simulations and discovered 100+ zero-day vulnerabilities across critical infrastructure, enterprise software, and open-source ecosystems.

**Building now:** [mcpbait](https://github.com/jankesec/mcpbait) — adversarial testing for MCP clients and AI agents · [macharden](https://github.com/jankesec/macharden) — macOS security audit and hardening engine · [variantx](https://github.com/jankesec/variantx) — advisory-driven variant hunting for vulnerability researchers

---

### Focus Areas

- **Vulnerability Research:** Root-cause analysis, reverse engineering, variant hunting, and coordinated vulnerability disclosure (CVD) across software architectures, network protocols, and enterprise bug bounty programs.
- **Offensive Security:** End-to-end adversary simulation, red team operations, out-of-band C2 research in authorized labs, and offensive capability development.
- **Penetration Testing:** Full-scope assessments spanning web and mobile applications (iOS/Android internals), internal/external networks, Active Directory and identity infrastructure, cloud environments, and AI agent surfaces.

---

### Selected Security Tooling

| Project | Focus & Capabilities | ★&nbsp;Stars |
| :--- | :--- | :---: |
| [**mcpbait**](https://github.com/jankesec/mcpbait) | Evidence-led red teaming for MCP clients and AI agents (13 modules across the agent intrusion lifecycle mapped to MITRE ATLAS, canary traps, memory and schema poisoning, HTML/JSON/SARIF reports, on PyPI). | [![mcpbait stars](https://img.shields.io/github/stars/jankesec/mcpbait?style=flat-square&color=111111&label=%E2%98%85)](https://github.com/jankesec/mcpbait/stargazers) |
| [**macharden**](https://github.com/jankesec/macharden) | Read-only macOS security audit, baseline drift and hardening engine (54 CIS, NIST SP 800-53 and MITRE ATT&CK checks, OASIS SARIF v2.1.0, CI gates, HTML5 dashboard, zero third-party dependencies). | [![macharden stars](https://img.shields.io/github/stars/jankesec/macharden?style=flat-square&color=111111&label=%E2%98%85)](https://github.com/jankesec/macharden/stargazers) |
| [**variantx**](https://github.com/jankesec/variantx) | Advisory-driven variant hunter: turns a GHSA advisory and its fix diff into ranked sibling leads with guard-gap analysis, terminal/JSON/Markdown/SARIF output. | [![variantx stars](https://img.shields.io/github/stars/jankesec/variantx?style=flat-square&color=111111&label=%E2%98%85)](https://github.com/jankesec/variantx/stargazers) |
| [**ghostlink**](https://github.com/jankesec/ghostlink) | Authorized-lab out-of-band C2 and data-transport research framework (9 channels, ECDHE/AES-256-GCM, XOR FEC parity, dead-drop and SQLi OOB bridge). | [![ghostlink stars](https://img.shields.io/github/stars/jankesec/ghostlink?style=flat-square&color=111111&label=%E2%98%85)](https://github.com/jankesec/ghostlink/stargazers) |
| [**driftnet2**](https://github.com/jankesec/driftnet2) | Kernel-level network sniffer, protocol dissector and credential exposure auditor powered by eBPF/XDP and libpcap (9 protocol engines, Hashcat-ready NTLMv2, blue-team exposure audit). | [![driftnet2 stars](https://img.shields.io/github/stars/jankesec/driftnet2?style=flat-square&color=111111&label=%E2%98%85)](https://github.com/jankesec/driftnet2/stargazers) |
| [**evilcorp-ios**](https://github.com/jankesec/evilcorp-ios) | Intentionally vulnerable iOS benchmark application with 30 hands-on challenges mapped to OWASP MASVS v2, MASWE and CWE, with embedded Frida scripts. | [![evilcorp-ios stars](https://img.shields.io/github/stars/jankesec/evilcorp-ios?style=flat-square&color=111111&label=%E2%98%85)](https://github.com/jankesec/evilcorp-ios/stargazers) |
| [**evilcorp-android**](https://github.com/jankesec/evilcorp-android) | Intentionally vulnerable Android benchmark application with 42 hands-on challenges mapped to OWASP MASVS v2, MASTG, MASWE and CWE, with embedded Frida/ADB/jadx scripts. | [![evilcorp-android stars](https://img.shields.io/github/stars/jankesec/evilcorp-android?style=flat-square&color=111111&label=%E2%98%85)](https://github.com/jankesec/evilcorp-android/stargazers) |

---

### Ecosystem Contributions & Disclosures

- **OWASP Foundation:** 10 merged pull requests — [Web Security Testing Guide (6)](https://github.com/OWASP/wstg/pulls?q=is%3Apr+author%3Ajankesec+is%3Amerged), [Cheat Sheet Series (2)](https://github.com/OWASP/CheatSheetSeries/pulls?q=is%3Apr+author%3Ajankesec+is%3Amerged), and [API Security Project (2)](https://github.com/OWASP/API-Security/pulls?q=is%3Apr+author%3Ajankesec+is%3Amerged).
- **Open Source Security Tooling:** 5 merged pull requests — [Metasploit Framework (2)](https://github.com/rapid7/metasploit-framework/pulls?q=is%3Apr+author%3Ajankesec+is%3Amerged), [Aqua Security Trivy (1)](https://github.com/aquasecurity/trivy/pulls?q=is%3Apr+author%3Ajankesec+is%3Amerged), and [ProjectDiscovery Nuclei Templates (2)](https://github.com/projectdiscovery/nuclei-templates/pulls?q=is%3Apr+author%3Ajankesec+is%3Amerged).
- **Vulnerability Research & Disclosures:** Credited author of [multiple CVEs](https://jankesec.com/cves/) across open-source packages, enterprise software, and network appliances (tracked via GitHub CNA / GHSA, NVD, and TR-CERT), alongside a coordinated disclosure track record across global bug bounty programs.

---

### Cryptographic Identity & Contact

Coordinated disclosures and signed communications:

```text
Identity        : Sevban Dönmez (jankesec)
PGP Fingerprint : FF0A 7D83 6751 CCE3 F9CC F574 FCF8 39FB 7F00 4626
Key ID          : FCF839FB7F004626
Public Key      : https://jankesec.com/pgp-key.txt
Verification    : https://jankesec.com/pgp/
Signed Comms    : contact@jankesec.com
```

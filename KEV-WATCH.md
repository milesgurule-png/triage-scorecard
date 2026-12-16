# KEV Watch

Every day, this repo checks what EPSS said about each newly confirmed exploited vulnerability **the day before** CISA added it to KEV.

**7 of 8** vulnerabilities CISA confirmed as exploited in the last 14 days had an EPSS score under 0.1 the day before, so an "EPSS ≥ 0.1" filter would not have flagged them.

| Added to KEV | CVE | Vendor / product | EPSS day before | Percentile | EPSS ≥ 0.1? |
|---|---|---|---:|---:|:---:|
| 2026-12-15 | [CVE-2026-123903](https://nvd.nist.gov/vuln/detail/CVE-2026-123903) | Broadcom VMware vCenter Server | 0.207 | 97.7% | ✅ flagged |
| 2026-12-15 | [CVE-2026-142119](https://nvd.nist.gov/vuln/detail/CVE-2026-142119) | ONLYOFFICE Workspace | 0.013 | 71.1% | ❌ missed |
| 2026-12-11 | [CVE-2026-140097](https://nvd.nist.gov/vuln/detail/CVE-2026-140097) | Vite Vite | 0.023 | 84.3% | ❌ missed |
| 2026-12-10 | [CVE-2026-0342](https://nvd.nist.gov/vuln/detail/CVE-2026-0342) | Palo Alto Networks PAN-OS | not scored | – | – |
| 2026-12-10 | [CVE-2026-105519](https://nvd.nist.gov/vuln/detail/CVE-2026-105519) | Microsoft Windows | not scored | – | – |
| 2026-12-10 | [CVE-2026-136858](https://nvd.nist.gov/vuln/detail/CVE-2026-136858) | JetBrains TeamCity | 0.017 | 77.7% | ❌ missed |
| 2026-12-10 | [CVE-2026-147577](https://nvd.nist.gov/vuln/detail/CVE-2026-147577) | Fortinet FortiAnalyzer and FortiManager | not scored | – | – |
| 2026-12-09 | [CVE-2026-131530](https://nvd.nist.gov/vuln/detail/CVE-2026-131530) | Cisco Secure Email Gateway | not scored | – | – |
| 2026-12-09 | [CVE-2026-142748](https://nvd.nist.gov/vuln/detail/CVE-2026-142748) | Microsoft .NET Framework | not scored | – | – |
| 2026-12-09 | [CVE-2026-144435](https://nvd.nist.gov/vuln/detail/CVE-2026-144435) | F5 AI Guardrails and Red Team | not scored | – | – |
| 2026-12-09 | [CVE-2026-145717](https://nvd.nist.gov/vuln/detail/CVE-2026-145717) | F5 BIG-IP APM | not scored | – | – |
| 2026-12-09 | [CVE-2026-23871](https://nvd.nist.gov/vuln/detail/CVE-2026-23871) | Meta Platforms WhatsApp | 0.005 | 43.1% | ❌ missed |
| 2026-12-09 | [CVE-2026-52910](https://nvd.nist.gov/vuln/detail/CVE-2026-52910) | Linux Kernel | 0.001 | 3.7% | ❌ missed |
| 2026-12-07 | [CVE-2026-145693](https://nvd.nist.gov/vuln/detail/CVE-2026-145693) | Microsoft Exchange Server | not scored | – | – |
| 2026-12-04 | [CVE-2026-139934](https://nvd.nist.gov/vuln/detail/CVE-2026-139934) | Microsoft Azure API Management (APIM) | not scored | – | – |
| 2026-12-04 | [CVE-2026-80325](https://nvd.nist.gov/vuln/detail/CVE-2026-80325) | Ping Identity PingIDM | 0.007 | 54.4% | ❌ missed |
| 2026-12-04 | [CVE-2026-80326](https://nvd.nist.gov/vuln/detail/CVE-2026-80326) | Ping Identity PingIDM | 0.006 | 50.4% | ❌ missed |
| 2026-12-03 | [CVE-2026-87887](https://nvd.nist.gov/vuln/detail/CVE-2026-87887) | Acronis Acronis Backup | not scored | – | – |

"Not scored" means EPSS had no score for that CVE yet, which is common for brand-new CVEs and is its own blind spot.

Updated 2026-12-16 from the [CISA KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) and [FIRST EPSS](https://www.first.org/epss/).

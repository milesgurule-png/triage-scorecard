# KEV Watch

Every day, this repo checks what EPSS said about each newly confirmed exploited vulnerability **the day before** CISA added it to KEV.

**23 of 28** vulnerabilities CISA confirmed as exploited in the last 14 days had an EPSS score under 0.1 the day before, so an "EPSS ≥ 0.1" filter would not have flagged them.

| Added to KEV | CVE | Vendor / product | EPSS day before | Percentile | EPSS ≥ 0.1? |
|---|---|---|---:|---:|:---:|
| 2026-12-22 | [CVE-2026-138442](https://nvd.nist.gov/vuln/detail/CVE-2026-138442) | ServiceNow ServiceNow AI Platform | 0.016 | 76.9% | ❌ missed |
| 2026-12-22 | [CVE-2026-145459](https://nvd.nist.gov/vuln/detail/CVE-2026-145459) | Apple iOS and iPadOS | not scored | – | – |
| 2026-12-18 | [CVE-2026-146857](https://nvd.nist.gov/vuln/detail/CVE-2026-146857) | Mitel MiCollab | not scored | – | – |
| 2026-12-18 | [CVE-2026-146859](https://nvd.nist.gov/vuln/detail/CVE-2026-146859) | Mitel MiCollab | not scored | – | – |
| 2026-12-18 | [CVE-2026-146868](https://nvd.nist.gov/vuln/detail/CVE-2026-146868) | Mitel MiCollab and MiVoice | not scored | – | – |
| 2026-12-18 | [CVE-2026-146879](https://nvd.nist.gov/vuln/detail/CVE-2026-146879) | Mitel MiCollab | not scored | – | – |
| 2026-12-18 | [CVE-2026-146888](https://nvd.nist.gov/vuln/detail/CVE-2026-146888) | Mitel MiCollab | not scored | – | – |
| 2026-12-18 | [CVE-2026-152070](https://nvd.nist.gov/vuln/detail/CVE-2026-152070) | Acronis Acronis Backup | not scored | – | – |
| 2026-12-18 | [CVE-2026-152079](https://nvd.nist.gov/vuln/detail/CVE-2026-152079) | Acronis Acronis Backup | not scored | – | – |
| 2026-12-18 | [CVE-2026-155111](https://nvd.nist.gov/vuln/detail/CVE-2026-155111) | Mitel MiCollab | not scored | – | – |
| 2026-12-18 | [CVE-2026-155112](https://nvd.nist.gov/vuln/detail/CVE-2026-155112) | Mitel MiCollab | not scored | – | – |
| 2026-12-18 | [CVE-2026-155117](https://nvd.nist.gov/vuln/detail/CVE-2026-155117) | Mitel MiCollab | not scored | – | – |
| 2026-12-17 | [CVE-2026-133146](https://nvd.nist.gov/vuln/detail/CVE-2026-133146) | Ping Identity PingAM | not scored | – | – |
| 2026-12-17 | [CVE-2026-151754](https://nvd.nist.gov/vuln/detail/CVE-2026-151754) | Barracuda Networks Email Security Gateway (ESG) | not scored | – | – |
| 2026-12-17 | [CVE-2026-154269](https://nvd.nist.gov/vuln/detail/CVE-2026-154269) | Drupal Core | not scored | – | – |
| 2026-12-16 | [CVE-2022-0342](https://nvd.nist.gov/vuln/detail/CVE-2022-0342) | Zyxel Multiple Firewalls | 0.949 | 99.9% | ✅ flagged |
| 2026-12-16 | [CVE-2022-26771](https://nvd.nist.gov/vuln/detail/CVE-2022-26771) | Apple Multiple Products | 0.011 | 67.3% | ❌ missed |
| 2026-12-16 | [CVE-2022-32793](https://nvd.nist.gov/vuln/detail/CVE-2022-32793) | Apple Multiple Products | 0.012 | 69.4% | ❌ missed |
| 2026-12-16 | [CVE-2023-45648](https://nvd.nist.gov/vuln/detail/CVE-2023-45648) | Apache Tomcat | 0.059 | 93.5% | ❌ missed |
| 2026-12-16 | [CVE-2024-25608](https://nvd.nist.gov/vuln/detail/CVE-2024-25608) | Liferay Portal and DXP | 0.010 | 63.4% | ❌ missed |
| 2026-12-16 | [CVE-2024-3157](https://nvd.nist.gov/vuln/detail/CVE-2024-3157) | Google Chromium | 0.008 | 59.8% | ❌ missed |
| 2026-12-16 | [CVE-2024-37152](https://nvd.nist.gov/vuln/detail/CVE-2024-37152) | Argo Project Argo CD | 0.023 | 84.5% | ❌ missed |
| 2026-12-16 | [CVE-2024-38474](https://nvd.nist.gov/vuln/detail/CVE-2024-38474) | Apache HTTP Server | 0.025 | 85.2% | ❌ missed |
| 2026-12-16 | [CVE-2025-29927](https://nvd.nist.gov/vuln/detail/CVE-2025-29927) | Vercel Next.js | 0.992 | 99.9% | ✅ flagged |
| 2026-12-16 | [CVE-2025-4123](https://nvd.nist.gov/vuln/detail/CVE-2025-4123) | Grafana Grafana | 0.974 | 99.9% | ✅ flagged |
| 2026-12-16 | [CVE-2025-4388](https://nvd.nist.gov/vuln/detail/CVE-2025-4388) | Liferay Portal and DXP | 0.039 | 90.7% | ❌ missed |
| 2026-12-16 | [CVE-2025-4576](https://nvd.nist.gov/vuln/detail/CVE-2025-4576) | Liferay Portal and DXP | 0.006 | 52.7% | ❌ missed |
| 2026-12-16 | [CVE-2025-46337](https://nvd.nist.gov/vuln/detail/CVE-2025-46337) | ADOdb ADOdb | 0.008 | 57.4% | ❌ missed |
| 2026-12-16 | [CVE-2025-54249](https://nvd.nist.gov/vuln/detail/CVE-2025-54249) | Adobe Experience Manager | 0.022 | 83.7% | ❌ missed |
| 2026-12-16 | [CVE-2026-120017](https://nvd.nist.gov/vuln/detail/CVE-2026-120017) | SAP NetWeaver AS ABAP and ABAP Platform | 0.004 | 39.9% | ❌ missed |
| 2026-12-16 | [CVE-2026-131524](https://nvd.nist.gov/vuln/detail/CVE-2026-131524) | Cisco Secure Firewall Adaptive Security Appliance (ASA) Software and Secure Firewall Threat Defense (FTD) Software | not scored | – | – |
| 2026-12-16 | [CVE-2026-142383](https://nvd.nist.gov/vuln/detail/CVE-2026-142383) | Fortinet FortiWeb | 0.025 | 85.3% | ❌ missed |
| 2026-12-16 | [CVE-2026-145705](https://nvd.nist.gov/vuln/detail/CVE-2026-145705) | Microsoft Windows | 0.729 | 99.5% | ✅ flagged |
| 2026-12-16 | [CVE-2026-41225](https://nvd.nist.gov/vuln/detail/CVE-2026-41225) | F5 BIG-IP | 0.004 | 32.5% | ❌ missed |
| 2026-12-16 | [CVE-2026-58072](https://nvd.nist.gov/vuln/detail/CVE-2026-58072) | Veeam Service Provider Console | 0.005 | 42.6% | ❌ missed |
| 2026-12-16 | [CVE-2026-58073](https://nvd.nist.gov/vuln/detail/CVE-2026-58073) | Veeam Service Provider Console | 0.003 | 26.3% | ❌ missed |
| 2026-12-16 | [CVE-2026-86934](https://nvd.nist.gov/vuln/detail/CVE-2026-86934) | Claris FileMaker Server | 0.003 | 26.2% | ❌ missed |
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

"Not scored" means EPSS had no score for that CVE yet, which is common for brand-new CVEs and is its own blind spot.

Updated 2026-12-22 from the [CISA KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) and [FIRST EPSS](https://www.first.org/epss/).

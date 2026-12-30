# KEV Watch

Every day, this repo checks what EPSS said about each newly confirmed exploited vulnerability **the day before** CISA added it to KEV.

**15 of 17** vulnerabilities CISA confirmed as exploited in the last 14 days had an EPSS score under 0.1 the day before, so an "EPSS ≥ 0.1" filter would not have flagged them.

| Added to KEV | CVE | Vendor / product | EPSS day before | Percentile | EPSS ≥ 0.1? |
|---|---|---|---:|---:|:---:|
| 2026-12-30 | [CVE-2026-107101](https://nvd.nist.gov/vuln/detail/CVE-2026-107101) | Trellix Trellix HX Console | 0.008 | 58.7% | ❌ missed |
| 2026-12-30 | [CVE-2026-107105](https://nvd.nist.gov/vuln/detail/CVE-2026-107105) | Trellix Trellix HX Console | 0.008 | 58.4% | ❌ missed |
| 2026-12-30 | [CVE-2026-13403](https://nvd.nist.gov/vuln/detail/CVE-2026-13403) | Trellix Trellix HX Console | 0.007 | 54.0% | ❌ missed |
| 2026-12-30 | [CVE-2026-149566](https://nvd.nist.gov/vuln/detail/CVE-2026-149566) | Broadcom VMware vCenter | 0.013 | 71.4% | ❌ missed |
| 2026-12-30 | [CVE-2026-160616](https://nvd.nist.gov/vuln/detail/CVE-2026-160616) | PaperCut PaperCut NG/MF | 0.005 | 46.7% | ❌ missed |
| 2026-12-30 | [CVE-2026-160618](https://nvd.nist.gov/vuln/detail/CVE-2026-160618) | PaperCut NG/MF | 0.006 | 50.8% | ❌ missed |
| 2026-12-30 | [CVE-2026-160619](https://nvd.nist.gov/vuln/detail/CVE-2026-160619) | PaperCut MF | 0.012 | 71.1% | ❌ missed |
| 2026-12-30 | [CVE-2026-94182](https://nvd.nist.gov/vuln/detail/CVE-2026-94182) | PaperCut PaperCut NG/MF | 0.008 | 57.1% | ❌ missed |
| 2026-12-29 | [CVE-2020-15175](https://nvd.nist.gov/vuln/detail/CVE-2020-15175) | GLPI Project / Teclib GLPI | 0.699 | 99.4% | ✅ flagged |
| 2026-12-29 | [CVE-2026-149358](https://nvd.nist.gov/vuln/detail/CVE-2026-149358) | CAREL boss Supervisors | not scored | – | – |
| 2026-12-29 | [CVE-2026-161211](https://nvd.nist.gov/vuln/detail/CVE-2026-161211) | Validator Nu.Validator | not scored | – | – |
| 2026-12-29 | [CVE-2026-52728](https://nvd.nist.gov/vuln/detail/CVE-2026-52728) | pluginsGLPI GenericObject | 0.007 | 54.2% | ❌ missed |
| 2026-12-28 | [CVE-2026-139968](https://nvd.nist.gov/vuln/detail/CVE-2026-139968) | Six Apart Movable Type | 0.022 | 83.8% | ❌ missed |
| 2026-12-28 | [CVE-2026-152654](https://nvd.nist.gov/vuln/detail/CVE-2026-152654) | SonicWall SMA1000 Appliances | 0.020 | 81.8% | ❌ missed |
| 2026-12-28 | [CVE-2026-155261](https://nvd.nist.gov/vuln/detail/CVE-2026-155261) | Rocket Software Rocket Terminal Emulator | 0.006 | 49.2% | ❌ missed |
| 2026-12-23 | [CVE-2026-125615](https://nvd.nist.gov/vuln/detail/CVE-2026-125615) | Six Apart Movable Type | 0.264 | 98.1% | ✅ flagged |
| 2026-12-23 | [CVE-2026-144980](https://nvd.nist.gov/vuln/detail/CVE-2026-144980) | Six Apart Movable Type | not scored | – | – |
| 2026-12-23 | [CVE-2026-156441](https://nvd.nist.gov/vuln/detail/CVE-2026-156441) | Quantum CatDV | 0.008 | 59.0% | ❌ missed |
| 2026-12-23 | [CVE-2026-156442](https://nvd.nist.gov/vuln/detail/CVE-2026-156442) | Quantum CatDV | 0.005 | 41.2% | ❌ missed |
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

"Not scored" means EPSS had no score for that CVE yet, which is common for brand-new CVEs and is its own blind spot.

Updated 2026-12-30 from the [CISA KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) and [FIRST EPSS](https://www.first.org/epss/).

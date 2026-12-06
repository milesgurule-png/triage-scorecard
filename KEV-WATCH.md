# KEV Watch

Every day, this repo checks what EPSS said about each newly confirmed exploited vulnerability **the day before** CISA added it to KEV.

**18 of 18** vulnerabilities CISA confirmed as exploited in the last 14 days had an EPSS score under 0.1 the day before, so an "EPSS ≥ 0.1" filter would not have flagged them.

| Added to KEV | CVE | Vendor / product | EPSS day before | Percentile | EPSS ≥ 0.1? |
|---|---|---|---:|---:|:---:|
| 2026-12-04 | [CVE-2026-139934](https://nvd.nist.gov/vuln/detail/CVE-2026-139934) | Microsoft Azure API Management (APIM) | not scored | – | – |
| 2026-12-04 | [CVE-2026-80325](https://nvd.nist.gov/vuln/detail/CVE-2026-80325) | Ping Identity PingIDM | 0.007 | 54.4% | ❌ missed |
| 2026-12-04 | [CVE-2026-80326](https://nvd.nist.gov/vuln/detail/CVE-2026-80326) | Ping Identity PingIDM | 0.006 | 50.4% | ❌ missed |
| 2026-12-03 | [CVE-2026-87887](https://nvd.nist.gov/vuln/detail/CVE-2026-87887) | Acronis Acronis Backup | not scored | – | – |
| 2026-11-30 | [CVE-2026-125160](https://nvd.nist.gov/vuln/detail/CVE-2026-125160) | TYPO3 TYPO3 CMS | 0.005 | 37.8% | ❌ missed |
| 2026-11-30 | [CVE-2026-61500](https://nvd.nist.gov/vuln/detail/CVE-2026-61500) | Rejetto HTTP File Server (HFS) | 0.023 | 83.8% | ❌ missed |
| 2026-11-27 | [CVE-2026-120705](https://nvd.nist.gov/vuln/detail/CVE-2026-120705) | OSGeo GeoServer | not scored | – | – |
| 2026-11-27 | [CVE-2026-129243](https://nvd.nist.gov/vuln/detail/CVE-2026-129243) | OSGeo GeoServer | not scored | – | – |
| 2026-11-27 | [CVE-2026-136716](https://nvd.nist.gov/vuln/detail/CVE-2026-136716) | Drupal Core | 0.010 | 62.3% | ❌ missed |
| 2026-11-25 | [CVE-2023-25914](https://nvd.nist.gov/vuln/detail/CVE-2023-25914) | Danfoss AK-SM 800A Series | 0.008 | 57.8% | ❌ missed |
| 2026-11-25 | [CVE-2023-25915](https://nvd.nist.gov/vuln/detail/CVE-2023-25915) | Danfoss AK-SM 800A Series | 0.010 | 64.7% | ❌ missed |
| 2026-11-25 | [CVE-2025-41450](https://nvd.nist.gov/vuln/detail/CVE-2025-41450) | Danfoss AK-SM 800A Series | 0.010 | 62.4% | ❌ missed |
| 2026-11-25 | [CVE-2026-103406](https://nvd.nist.gov/vuln/detail/CVE-2026-103406) | Hewlett Packard Enterprise (HPE) Juniper Session Smart Conductor and Session Smart Router | 0.005 | 44.5% | ❌ missed |
| 2026-11-25 | [CVE-2026-133275](https://nvd.nist.gov/vuln/detail/CVE-2026-133275) | Mitel MiCollab | 0.002 | 15.7% | ❌ missed |
| 2026-11-25 | [CVE-2026-133303](https://nvd.nist.gov/vuln/detail/CVE-2026-133303) | Mitel MiCollab | 0.005 | 46.6% | ❌ missed |
| 2026-11-25 | [CVE-2026-133311](https://nvd.nist.gov/vuln/detail/CVE-2026-133311) | Mitel MiCollab | 0.003 | 17.3% | ❌ missed |
| 2026-11-25 | [CVE-2026-133323](https://nvd.nist.gov/vuln/detail/CVE-2026-133323) | Mitel MiCollab | 0.017 | 77.2% | ❌ missed |
| 2026-11-25 | [CVE-2026-133324](https://nvd.nist.gov/vuln/detail/CVE-2026-133324) | Mitel MiCollab | 0.003 | 23.7% | ❌ missed |
| 2026-11-25 | [CVE-2026-133469](https://nvd.nist.gov/vuln/detail/CVE-2026-133469) | Vates Xen Orchestra | 0.008 | 56.7% | ❌ missed |
| 2026-11-24 | [CVE-2026-131914](https://nvd.nist.gov/vuln/detail/CVE-2026-131914) | Idunno AntiCsrf | 0.006 | 50.4% | ❌ missed |
| 2026-11-24 | [CVE-2026-132165](https://nvd.nist.gov/vuln/detail/CVE-2026-132165) | Drupal Core | not scored | – | – |
| 2026-11-24 | [CVE-2026-132224](https://nvd.nist.gov/vuln/detail/CVE-2026-132224) | Optimizely Web Experimentation | 0.004 | 37.6% | ❌ missed |
| 2026-11-23 | [CVE-2026-133968](https://nvd.nist.gov/vuln/detail/CVE-2026-133968) | Project MONAI MONAI Label | 0.038 | 90.2% | ❌ missed |
| 2026-11-23 | [CVE-2026-134624](https://nvd.nist.gov/vuln/detail/CVE-2026-134624) | N-able MailAssure | not scored | – | – |

"Not scored" means EPSS had no score for that CVE yet, which is common for brand-new CVEs and is its own blind spot.

Updated 2026-12-06 from the [CISA KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) and [FIRST EPSS](https://www.first.org/epss/).

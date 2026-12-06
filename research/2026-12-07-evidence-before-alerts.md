# Defensive Threat Intelligence: Evidence Before Alerts

**AK.Ita | 2026-12-07 (JST) | Japan-focused defensive security research**

Early warning requires more than collecting CVEs. A useful alert preserves where the information came from, when it appeared, whether exploitation was observed, and what defenders can actually do.

This is a manual review of public primary sources, not an original vulnerability discovery, laboratory exploit reproduction, or a claim that a production monitoring system has passed these checks.

## Evidence review

| Case | Confirmed source evidence | Monitoring lesson |
| --- | --- | --- |
| Drupal Protected Download (CVE-2026-142429) | Drupal published its advisory on December 2; the GitHub Advisory Database listing appeared December 5. Fixed in 2.1.2. The listing was unreviewed at the time of review. | Vendor-first monitoring matters: the observed difference is three calendar days, not a measured 72-hour delay. A default reviewed-only GitHub API query can miss unreviewed records. |
| OpenLearnX (CVE-2026-41900) | The GitHub advisory title says Critical, while its structured severity is High (CVSS 8.8). Repository advisory: April 19; database publication: April 23; database update: December 5. Fixed in 2.0.3. | An updated record is not necessarily a newly disclosed vulnerability. Preserve structured severity and its provenance separately from title text. |
| Movable Type (CVE-2026-125615) | The vendor reported exploitation; JPCERT/CC attributes this observation to the vendor. Fixed versions include 9.3.2, 9.0.12 and 8.8.8. | Treat exploitation as vendor-reported, not as two independent observations. Prioritize affected installations, apply vendor fixes and investigate suspicious activity. A Japanese victim count is not established by these notices. |
| Microsoft 365 device-code phishing | Huntress reported 468 rogue device registrations across 326 identities in 305 organizations in November. These figures describe its own observed dataset, not global or Japanese totals. | Monitor anomalous authentication and device registrations even without a CVE. Investigate registered devices and revoke affected sessions or tokens; password changes alone may be insufficient. |
| LY Corporation (December 4) | The company disclosed unintended transmission of user data due to a configuration error. It reported remedial measures and no identified secondary misuse as of its statement. | Keep privacy incidents and confirmed external intrusion separate. Do not infer an attacker where the source does not establish one. |

## Proposed regression criteria

These are test requirements, not completed test results.

1. **Source coverage:** monitor vendor advisories independently of aggregation feeds; record source publication and first observation timestamps.
2. **GHSA coverage:** explicitly handle reviewed, unreviewed and malware categories; report coverage failures and verify pagination.
3. **Temporal accuracy:** distinguish original publication, modification, first observation and actual escalation. Deduplicate advisory aliases without losing provenance.
4. **Severity:** store structured severity, CVSS version/vector when available, and source attribution; flag conflicts instead of silently promoting title keywords.
5. **Exploitation and Japan relevance:** distinguish observed exploitation, public PoC and theoretical impact. Do not infer domestic victims or attacker attribution from product usage or worldwide observations.
6. **CVE-less threats:** include identity abuse, supply-chain and agent-security research where supported; record the evidence and defensive action even when no CVE exists.
7. **Incident classification:** distinguish intrusion, exposure, misconfiguration and unconfirmed claims; retain the original organization's wording and date.
8. **Coverage transparency:** distinguish a successful check with no relevant findings from an unavailable, incomplete or failed source. Unknown is not zero.

## Primary sources

- Drupal: [Protected Download advisory](https://www.drupal.org/sa-contrib-2026-375)
- GitHub: [CVE-2026-142429 advisory search](https://github.com/advisories?query=CVE-2026-142429)
- GitHub Docs: [Global security advisories API](https://docs.github.com/en/rest/security-advisories/global-advisories)
- GitHub: [OpenLearnX advisory](https://github.com/advisories/GHSA-8h25-q488-4hxw)
- Six Apart: [Movable Type security release](https://movabletype.org/news/2026/12/mt-932-released.html)
- JPCERT/CC: [Movable Type alert](https://www.jpcert.or.jp/english/at/2026/at260036.html)
- Huntress: [Device-code phishing and Microsoft 365 registrations](https://www.huntress.com/blog/device-code-phishing-m365-registrations)
- LY Corporation: [December 4 disclosure](https://www.lycorp.co.jp/ja/privacy-security/announcement/021037/)

## 日本語要約

脆弱性データベースへの掲載を待つだけでは、早期警戒として不十分な場合がある。今回、Drupal公式発表とGitHub Advisory Databaseへの掲載に暦日で3日の差を確認した。また、重要度の表記と構造化データの不一致、過去の脆弱性情報の更新、実悪用の情報源の重複、CVEのない認証攻撃、設定ミスによる情報漏えいを区別する必要性を整理した。

日本への波及可能性と国内被害の確認は別の判定とする。未確認情報を断定せず、監視失敗を「異常なし」と扱わないことを目指す。上記の改善観点は今後の回帰テストの要件であり、実装済み・本番稼働済みを意味しない。

## Scope and corrections

Public-source defensive research only. No unauthorized scanning, exploitation or access to third-party systems. No claim of exhaustive source coverage. Corrections and reproducible source references are welcome.

# Weekly AI dataset re-verification — 2026-12-14

Automated weekly check of `data/laws.json` (v2.0, 37 entries) for dead
source links, stale tier/effective-date/penalty info, and gaps against
newly enacted AI laws worldwide. No dataset edits were made in this PR —
every finding below needs human legal judgement before it's applied.

**Sanity check:** `python3 test_engine.py` — **23/23 passed.**

## (a) Dead / redirected source links

**Not completed this cycle.** The automated dead-link sweep (`curl` against
all 37 `source` URLs) was blocked by this session's network/permission
policy before any URL could be checked, and a same-session retry via
another tool was withheld per this session's own safety rules rather than
silently worked around. No link status (live, dead, or redirected) can be
reported for this run — treat all 37 links as **unverified**, not as
passing. Recommend re-running the dead-link sweep from a session with
broader egress (or manually) before the next cycle.

## (b) Entries with stale tier / effective-date / penalty info

No `pending → applies` flips are due yet: the two pending entries (`CO_ADMT`,
`NY_RAISE`) both take effect Jan 1, 2027, which hasn't arrived. All items
below are judgement calls (wording/penalty/nuance changes), not mechanical
fixes, so none were auto-applied.

| Entry | Finding | Confidence | Source |
|---|---|---|---|
| `NY_RAISE` | A chapter amendment signed Mar 27, 2026 cut the civil penalty cap to $1M (first)/$3M (subsequent) and replaced the original "unreasonable risk of critical harm" deployment prohibition with disclosure/safety-plan duties. `tier_override: pending` and Jan 1, 2027 date are still correct; `enf`/`ai` text is now stale. | Medium-high | [Wiley](https://www.wiley.law/alert-New-York-Finalizes-RAISE-Act-for-Frontier-AI-Models-Law-Takes-Effect-January-1-2027), [Davis Polk](https://www.davispolk.com/insights/client-update/governor-hochul-signs-final-version-responsible-ai-safety-and-education) |
| `CT_CTDPA` | Beyond the July 1, 2026 changes already captured, a further bill (SB 4) adds more amendments effective Oct 1, 2026 plus a data-broker registration regime starting Jan 1, 2027 — not reflected in `tier_reason`. | Medium | [WilmerHale](https://www.wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law/20260731-connecticut-amends-its-data-privacy-act-to-increase-data-protections) |
| `UT_UAIPA` | A further 2026-session bill, HB 320 ("Office of Artificial Intelligence Policy Amendments," Ch. 127), amended the Act again on top of the 2025 SB 226/SB 332 amendments already captured. Substance of HB 320 not yet confirmed. | Medium | [le.utah.gov HB0320 enrolled](https://le.utah.gov/Session/2026/bills/enrolled/HB0320.pdf) |
| `IL_HB3773` | Dataset says "draft rules issued Dec 2025" — stale. IDHR published proposed notice rules May 15, 2026, then temporarily withdrew them in June 2026; no final rules exist as of the latest sources (~Oct 2026). The statute itself remains in force. | Medium | [Seyfarth](https://www.seyfarth.com/news-insights/illinois-department-of-human-rights-temporarily-withdraws-proposed-rules-on-use-of-artificial-intelligence-in-employment.html) |
| `STATE_CHATBOT` | Dataset's "California, Utah, and others" framing significantly undercounts the landscape: ~15 states now have enacted chatbot-disclosure laws, 10 signed in 2026 alone (incl. Nebraska, Oregon, Washington, Idaho, New Jersey, Maine). | High | [Orrick](https://www.orrick.com/it-IT/Insights/2026/04/2026-State-Chatbot-Laws-Key-Provisions-and-Regulatory-Trends), [Bloomberg Law](https://news.bloomberglaw.com/payroll/ai-chatbot-laws-are-emerging-as-a-hot-ticket-item-for-states) |
| `OTHER_STATES` | "13+ states in effect by end of 2025" is stale. 2026 added Alabama, Louisiana, Oklahoma, and Vermont; trackers now put the total at ~23–24 states with comprehensive privacy laws. | High | [Multistate](https://www.multistate.us/insider/2026/10/28/twenty-four-states-now-have-comprehensive-consumer-privacy-laws), [FPF](https://fpf.org/blog/fpf-releases-third-annual-report-on-the-state-comprehensive-privacy-law-landscape/) |
| `EU_AI_ACT` | Article 50 transparency did take effect Aug 2, 2026 as stated, but the Digital Omnibus added a further carve-out not captured: the Article 50(2) machine-readable-marking duty for AI systems already on the market *before* Aug 2, 2026 was pushed to Dec 2, 2026 (new systems from Aug 2, 2026 are unaffected). The transparency-violation penalty (up to €15M / 3% global turnover) also isn't mentioned in `enf`. | Medium | [Goodwin](https://www.goodwinlaw.com/en/insights/publications/2026/08/alerts-technology-dpc-eu-ai-act-transparency-obligations-now-in-force) |
| `KR_AI_BASIC` | Grace-period framing needs nuance: MSIT may extend the 2026 grace period depending on conditions, and sources differ on whether fact-finding investigations (vs. only fines) are also paused. | Medium | [trade.gov](https://www.trade.gov/market-intelligence/south-korea-ai-basic-act) |
| `VN_AI_LAW` | "Implementing decrees are still developing" is now stale — Decree No. 142/2026/ND-CP was issued Apr 30, 2026 and took effect May 1, 2026 with detailed implementation guidance (risk classification, registration, user rights, data protection, sandboxes). The PM's official high-risk AI system list is still pending. | High | [baochinhphu.vn](https://en.baochinhphu.vn/viet-nams-law-on-artificial-intelligence-111260715113551787.htm), [Digital Policy Alert](https://digitalpolicyalert.org/event/39733-decree-implementing-law-on-ai-including-ai-authority-governance-enters-into-force-no-1422026n-cp) |
| `TW_AI_BASIC` | "MODA's risk-classification framework is forthcoming" is stale — MODA released AI Risk Classification Framework v1.0 on July 7, 2026 under Article 16. It currently binds government agencies, not the private sector directly, so the "watch" tier and "no direct private-sector obligations yet" conclusion is still right, but the citation should point to the released framework. | High | [MODA press release](https://moda.gov.tw/en/press/press-releases/18316) |
| `CN_AI` | The grouped 2022–2025 rules are missing a materially new 2026 instrument: CAC (with NDRC/MIIT et al.) issued "Interim Measures for Anthropomorphic AI Interactive Services" (adopted ~Apr 10, 2026, effective Jul 15, 2026) — anti-addiction / minor-protection rules for companion/emotional AI — plus May 2026 joint Implementation Opinions on AI Agents. | Medium-high | [Caixin Global](https://caixinglobal.com/2026-07-16/chinas-first-ai-companion-rules-to-curb-addiction-protect-minors-102464887.html) |

**No material change found:** `CO_ADMT` (Jan 1, 2027 date still correct; note ongoing xAI litigation/AG rulemaking as a watch item, not a dataset error), `TX_TRAIGA`, `CA_SB53`, `CA_AB2013`, `TN_ELVIS`, `JP_AI_ACT`, `UAE_AI`, `COE_AI_CONVENTION` (still not in force).

## (c) Candidate new laws to add

| Candidate | Jurisdiction | What it does | Binding? | Effective | Confidence | Source |
|---|---|---|---|---|---|---|
| Illinois Artificial Intelligence Safety Measures Act (SB 315) | Illinois, US | Frontier-AI safety law: large frontier developers (>$500M revenue) must publish safety frameworks, undergo third-party annual audits, report critical incidents within 72h; whistleblower protections; AG enforcement up to $1M/$3M penalties. Same category as `CA_SB53`/`NY_RAISE`, already in dataset for other states — this is a genuine Illinois-specific gap. | Binding | Signed Jul 6, 2026; effective date disputed across sources (Jan 1, 2027 per Greenberg Traurig vs. Jan 1, 2028 per Gizmodo/Insurance Journal — confirm against bill text before adding). | High (real/in-scope); effective date needs confirmation | [Greenberg Traurig](https://www.gtlaw.com/en/insights/2026/7/illinois-enacts-artificial-intelligence-safety-measures-act) |
| California SB 1111 (digital replicas) | California, US | Adds AI "digital replicas" (voice/likeness) to CA's right-of-publicity statute (Civil Code §3344) and criminal false-personation law. Conceptually overlaps `TN_ELVIS` but is CA-specific and not currently covered. | Binding | Signed Sep 30, 2026 (Ch. 862); effective Jan 1, 2027. | High | [Digital Policy Alert](https://digitalpolicyalert.org/event/44211-california-governor-signed-bill-on-digital-replicas-sb-1111-into-law-as-chapter-862-of-the-statutes-of-2026) |
| California SB 1000 (AI Transparency Act amendment) | California, US | Removes the 1,000,000-monthly-user threshold from CA's existing AI Transparency Act, broadly expanding who must comply with AI content-labeling duties. Distinct from `CA_AB2013` (training-data transparency). | Binding, urgency clause | Effective immediately Sep 30, 2026 (Ch. 861). | Medium-high (threshold-removal scope not fully confirmed across sources) | [National Law Review](https://natlawreview.com/article/california-enacts-ai-spokespeople-chatbots-and-content-disclosures-laws) |

No other new national AI laws found in the broader worldwide sweep (India's binding IT Rules AI amendment predates this window and is narrow; Brazil's PL 2338 AI Act remains unenacted as of early Nov 2026).

## Recommended next actions

1. Re-run the dead-link sweep from an environment that can reach these government/standards-body hosts directly.
2. Legal review of the `NY_RAISE`, `CT_CTDPA`, `UT_UAIPA`, `IL_HB3773`, `STATE_CHATBOT`, `OTHER_STATES`, `EU_AI_ACT`, `KR_AI_BASIC`, `VN_AI_LAW`, `TW_AI_BASIC`, and `CN_AI` entries above, then update `ai`/`enf`/`tier_reason` text as warranted.
3. Decide whether to add the three Illinois/California candidates as new entries, confirming exact effective dates against primary bill text first.

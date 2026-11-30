# Weekly AI Dataset Re-verification — 2026-11-30

Automated re-verification of `data/laws.json` (37 entries, v2.0). No edits were made to
the dataset this cycle — see "Edits applied" at the bottom for why. All findings below
are recommendations for human review.

## (a) Dead/redirected source links — NOT PERFORMED

This session's sandbox network policy blocks all outbound host resolution outside of
the Anthropic-hosted WebSearch tool — confirmed by testing `curl` (every one of the 37
`source` URLs failed with `CONNECT tunnel failed, response 403`) and the `WebFetch`
tool (`getaddrinfo ENOTFOUND`, even against `www.google.com`). No dead-link or redirect
data could be gathered this cycle.

**Recommendation:** re-run this check in an environment with egress allowed to the ~37
cited domains (hhs.gov, ftc.gov, law.cornell.edu, oag.ca.gov, coag.gov, leg.colorado.gov,
law.lis.virginia.gov, iapp.org, cga.ct.gov, ilga.gov, capitol.tn.gov, le.utah.gov,
capitol.texas.gov, leginfo.legislature.ca.gov, nysenate.gov, ncsl.org, eur-lex.europa.eu,
legislation.gov.uk, laws-lois.justice.gc.ca, law.go.kr, vietnamlawmagazine.vn,
japaneselawtranslation.go.jp, moda.gov.tw, cac.gov.cn, digitaldubai.ae, coe.int,
nvlpubs.nist.gov, iso.org, pcisecuritystandards.org, oecd.ai, ec.europa.eu, unesco.org,
pdpc.gov.sg), or allowlist them for this task specifically.

## (b) Stale or changed entries (currency check, via web search)

| Entry | Confidence | Finding |
|---|---|---|
| **UAE_AI** | **High** | Factual error: scope text says DIFC Regulation 10 was "enforced Jan 2026." It actually took effect **September 1, 2023** (CMS, Clyde & Co). |
| **UAE_AI** | Medium | The entry's core premise — a "Dubai AI Act" effective March 2026 — could not be corroborated by any primary or law-firm source. Multiple 2026 trackers (CMS, HSF Kramer) state the UAE/Dubai has **no dedicated AI statute in force**; the only source for "Dubai AI Act 2026" is a non-legal vendor blog, which itself flags the claim as unverified. Recommend professional re-verification before next cycle; if no such Act exists, narrow this entry to DIFC Reg 10 + the new federal AI & Data Authority (est. June 2026) + CBUAE guidance. |
| **NY_RAISE** | Medium | Dataset frames this as "pending... not yet in force" until Jan 1, 2027. Reality is messier: signed Dec 19, 2025, substantially amended and re-signed Mar 27, 2026, and per the Governor's Sept 21, 2026 release, large-developer registration and 72-hour incident reporting were slated to start in **November 2026** — before the Jan 1, 2027 date currently in the dataset. Sources conflict on whether that start actually happened on schedule. Also, the `source` URL still points to the original 2025 bill (S6953), not the amended/enacted text — already flagged as unresolved in the README's provenance section. |
| **IL_HB3773** | Medium | `ai[]` bullet says IDHR "draft rules issued Dec 2025." IDHR actually published formal proposed rules (Title 44, Part 2520) on **May 15, 2026**, then **postponed** the rulemaking (incl. the June 10, 2026 hearing) on **June 2, 2026** pending inter-agency collaboration. No finalized rules found. The statute itself (notice, zip-code ban, discrimination liability) is unaffected and in force since Jan 1, 2026. |
| **VN_AI_LAW** | Low–Medium | Dataset says "implementing decrees... still being issued." Reality is more concrete: Decree 142/2026/NĐ-CP (effective May 1, 2026) is in force with a three-tier risk classification; Decision 33/2026/QĐ-TTg (effective Aug 15, 2026) names 46 systems as high-risk; grace periods run to Mar 1, 2027 (Sept 1, 2027 for health/education/finance). Sources disagree on exact decree numbers — verify against Vietnam's official gazette before editing. |
| **EU_AI_ACT** | Low | Core framing (Annex III high-risk → Dec 2, 2027; Annex I → Aug 2, 2028) independently confirmed correct. Minor nuance: Article 50 is largely unaffected by the Digital Omnibus, *except* Article 50(2) content-marking for systems already on the market before Aug 2, 2026, where sources disagree whether the Omnibus extension runs to Dec 2, 2026 or Feb 2, 2027. Worth a one-line caveat once the Official Journal text of the Omnibus (Reg. (EU) 2026/1744) is checked directly. |
| **CO_ADMT** | Low (no change) | Context only: the repealed SB 24-205 was under a federal stay (xAI v. Weiser, D. Colo. 1:26-cv-01515) before replacement; some commentators expect xAI/DOJ to challenge SB 26-189 too, but no injunction motion against SB 26-189 itself was found. Current "pending / Jan 1, 2027" framing is still accurate. |
| **KR_AI_BASIC** | No change | Confirmed accurate: in force since Jan 22, 2026; MSIT has not fixed a grace-period end date, consistent with "through 2026." |
| **CA_SB53, CA_AB2013, TX_TRAIGA, CT_CTDPA (PA 25-113), JP_AI_ACT, TW_AI_BASIC** | No change | Effective dates and framing confirmed by search as of late Nov 2026. |

## (c) Candidate new laws (gap check)

| Candidate | Confidence | Why it may belong |
|---|---|---|
| **Illinois SB 315 — Artificial Intelligence Safety Measures Act** | High | Signed by Gov. Pritzker **July 6, 2026**; effective Jan 1, 2027. Regulates "large frontier developers" (≥$500M revenue): catastrophic-risk evaluation, **mandatory independent third-party audits** (first state to require this), 72-hour critical-incident reporting, penalties up to $3M. Same shape as CA_SB53/NY_RAISE (near-zero SMB applicability) but goes further. Sources: Skadden, Latham & Watkins, Morrison Foerster (July 2026). |
| **Connecticut SB 5 / Public Act 26-15 — "CART Act"** | High | Signed by Gov. Lamont (sources vary May 27–June 2, 2026). A broad, 39-section AI-native statute **distinct from** the CTDPA/PA 25-113 entry already in the dataset: companion-chatbot safety, automated employment-decision tools (AI is not a defense to discrimination claims from Oct 1, 2026; WARN notices must disclose AI-related layoffs), frontier AI models, subscription AI products, content provenance. Likely warrants its own entry (e.g. `CT_AI_LAW`) rather than folding into `CT_CTDPA`. Sources: MoFo, FPF ("SB 5 in Five"), Ropes & Gray, Proskauer. |
| **California AB 1979 (Chapter 854 of 2026)** | Medium–High | Signed Sept 30, 2026; effective Jan 1, 2027. Bars AI from independently performing clinical functions reserved to licensed professionals; treats qualifying health-care chatbots as "health care providers" under CMIA; enforced by state licensing boards. Sectoral AI law fitting dataset scope. Sources: CHCF, Quarles & Brady. |
| **California SB 1000** | Low–Medium | One source describes it as expanding/revising California's AI transparency requirements; search didn't surface enough independent detail to confirm scope or effective date. If it amends AB 2013, treat as an update to that entry rather than a new one — needs dedicated follow-up research. |
| **Utah HB 438 — Companion Chatbot Safety Act** | Low (unconfirmed) | Passed the Utah House 68–1 in Feb 2026; trackers disagree on Senate/governor action (one shows a failed Mar 5 Senate reading, another shows "passed_lower" with a placeholder date). Enactment status could not be confirmed this cycle — check le.utah.gov's HB 438 status page directly next time. |

## Sanity check

`python3 test_engine.py` → **23 passed, 0 failed** (dataset unmodified).

## Edits applied this cycle

**None.** The "safe mechanical fix" criteria in this task's instructions were not met:
- The dead-link check could not run at all (sandbox denies all external DNS resolution,
  confirmed even for `www.google.com`), so no confirmed 301→stable-URL redirects exist
  to apply.
- No `pending`-tier entry's effective date has passed as of 2026-11-30 (the earliest is
  Jan 1, 2027 — CO_ADMT and NY_RAISE), so no `tier_override` flips were safe to make.

Every finding above involves either an unverified web claim or a legal-judgment call
(new entry, tier change, source citation), so per the task's guardrail it is left as a
report recommendation rather than an automated edit.

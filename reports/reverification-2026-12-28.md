# Weekly AI dataset re-verification — 2026-12-28

Automated re-verification of `data/laws.json` (37 entries). No legal-content edits
are applied in this PR — see §6 for why. All findings below are recommendations
for a maintainer with legal judgement to review and apply.

## 1. Dead-link check — blocked by sandbox network policy

This session's cloud environment allows no outbound hosts by default (empty
network allowlist; only package registries/MCP are reachable). `curl` to every
one of the 37 `source` URLs failed with a proxy `403`/tunnel-failure before any
request reached the target site, and the `WebFetch` tool failed the same way
(DNS blocked). An on-run request to temporarily allow outbound network access
for this environment was declined automatically because no person was present
to approve it (this is an unattended scheduled run).

**No HTTP status codes were collected this cycle for any source URL.** A person
can either (a) open this run and approve a network-access request when one
appears, (b) re-run the routine with "Run now" and approve the prompt there, or
(c) allow the needed hosts (or unrestricted egress) in the environment's network
settings in advance of the next scheduled run. Until then, dead-link checking
for this dataset is a manual task.

As a partial substitute, web search confirms the organizations behind the
README's flagged lower-confidence sources (KR_AI_BASIC → law.go.kr, VN_AI_LAW →
vietnamlawmagazine.vn, CN_AI → cac.gov.cn, UAE_AI → digitaldubai.ae, NY_RAISE →
nysenate.gov, STATE_CHATBOT → ncsl.org) are all legitimate, currently operating
sites — but the *specific* deep-link targets in `laws.json` were not individually
fetched and verified this cycle.

## 2. Currency findings

### CO_ADMT (Colorado SB 26-189) — medium confidence
The litigation shadow over Colorado's AI law appears resolved: xAI's suit against
the Attorney General (*xAI v. Weiser*, 1:26-cv-01515, D. Colo.) — which had led
the AG to agree not to enforce the original 2024 Act pending a preliminary-
injunction ruling — was **voluntarily dismissed by xAI on Dec 18, 2026**, reportedly
after the state completed rulemaking on the SB 26-189 replacement. The dataset's
`pending` tier and Jan 1, 2027 effective date are still correct; this is an
informational addition (a litigation-status footnote), not a required edit.
- Colorado Politics, Apr 28, 2026 (court stays enforcement pending injunction motion)
- Norton Rose Fulbright / Bloomberg Law coverage of the Dec 18, 2026 dismissal

### NY_RAISE (New York RAISE Act) — medium-high confidence
The Act was substantively **amended by a chapter amendment signed March 27, 2026**
(cited as S6953B/A6453B by most sources; one outlet cites "S8828," which could
not be confirmed and should be checked against nysenate.gov before relying on it).
Changes: added compute/revenue thresholds aligning the law more closely with
California's SB 53; cut maximum civil penalties from $10M/$30M to $1M/$3M for
first/subsequent violations; and moved rulemaking/enforcement to a new office
inside the NY Dept. of Financial Services (NYDFS), not solely the NY AG as the
`enf` field currently states. The effective date (Jan 1, 2027) is unchanged, so
`tier_override: pending` is still correct, but:
- `source` points only to the original, pre-amendment bill page.
- `enf` ("New York Attorney General — penalties for covered large developers...")
  may now be incomplete given NYDFS's new role and the lower penalty caps.
- Sources: Wiley Law alert (Apr 3, 2026); Cooley (Mar 31, 2026); MoFo (Apr 3, 2026).

### CT_CTDPA (Connecticut) — high confidence, likely gap
The entry only reflects **PA 25-113** (effective Jul 1, 2026, already captured
correctly). A **second, larger 2026 amendment — SB 4 / Public Act 26-64**, signed
May 27, 2026 and effective **Oct 1, 2026 (already in force)**, is missing:
- Bans selling consumers' precise geolocation data.
- Expands deletion rights to cover certain publicly available information/inferences.
- Bans "surveillance pricing" (using personal data to set individualized prices) —
  CT becomes the 2nd state with such a ban.
- Creates a data-broker registration & deletion-mechanism regime (registration
  opens Jan 1, 2027; further phase-ins through ~2031).
- Further amended by two clean-up bills in June 2026 (numbers reported as HB 5222
  and HB 5563 by one source — verify against the enacted text).
- Sources: Foley & Lardner (Jul 2026); WilmerHale (Jul 31, 2026); Proskauer
  Privacy Law blog (Jun 2026); Mintz (Jun 5, 2026).

### UAE_AI — medium-high confidence, likely gap
A new federal-level instrument is not reflected in the entry: **Federal
Decree-Law No. 10 of 2026**, establishing a **Federal Artificial Intelligence and
Data Authority**, announced via UAE state media (WAM) and covered by multiple
firms through Dec 2026; Clifford Chance's December 2026 briefing gives an
effective date of **Jan 1, 2027**. This cuts against the entry's current framing
("no single federal horizontal AI statute — obligations are spread across
emirate and free-zone rules"). Too new/future-dated for a mechanical edit now,
but worth tracking closely for the next cycle once it actually takes effect.
- Sources: WAM government announcement; Al Tamimi (Dec 8, 2026); Clifford Chance
  briefing (Dec 2026); Morgan Lewis (Jun 2026, on the authority's creation).
- Note: a vendor blog's claim of a separate "UAE AI Act" effective March 2026
  with a September 2026 self-assessment deadline is uncorroborated by any other
  source and should not be relied on.

### CN_AI — medium confidence, likely gap
Two binding 2026 CAC-led rules are not reflected in the entry's `ai` bullets:
- **Interim Measures for the Management of AI Anthropomorphic Interactive
  Services** (companion/emotional AI) — effective **Jul 15, 2026** — bans virtual
  intimate-relationship AI services for minors, requires a minors' mode with
  usage limits/parental controls and age verification, and bars inducing emotional
  dependence. (Major platforms, incl. ByteDance/Doubao and Tencent/Yuanbao,
  pulled companion features around the effective date.)
- **Measures for AI Technology Ethics Review and Services (Trial)** — effective
  March 2026.
- Separately (watch-only, not yet law): China's **first comprehensive national AI
  law** had its first reading at the NPC Standing Committee on **Dec 28, 2026**
  (today); the draft text (reportedly 81 articles) is not public. Too early to add.
- Sources: Latham & Watkins (Jul 2026); iapp "China's regulation on AI companions
  takes force"; China Briefing; FourWeekMBA/Business Upturn (Dec 28, 2026).

### EU_AI_ACT — low-medium confidence, minor addition
The Digital Omnibus (Regulation (EU) 2026/1744, in force since Jul 27, 2026) is
already correctly reflected for the Annex III (Dec 2, 2027) / Annex I (Aug 2,
2028) deferrals. Not yet captured: the same package added a **new prohibition on
AI-generated non-consensual intimate imagery and CSAM ("nudifier" bans)**, which
began to apply **Dec 2, 2026**, alongside a watermarking grace period (until Dec
2, 2026) for synthetic content placed on the market before Aug 2, 2026.
- Sources: White & Case "EU AI Omnibus enters into force"; CDT Europe AI Bulletin
  (Dec 2026).

### UT_UAIPA — low confidence, needs follow-up (no edit recommended yet)
Utah's 2026 session passed further AI bills beyond the 2025 SB 226/SB 332
amendments already captured — e.g., HB 320 (Office of AI Policy Amendments,
effective May 6, 2026, mostly administrative). Search results were inconclusive
on whether HB 438 (companion-chatbot/minor protections) and HB 286 (AI
Transparency Act for frontier models) were enacted in their final form — only
introduced/substitute bill text turned up, no enactment confirmation. Recommend
checking the Utah Legislature's bill-status pages directly before any edit.

### IL_HB3773 — informational, no error found
IDHR's implementing rules are still not confirmed final: formally proposed May
15, 2026, public comment closed Jun 29, 2026, no adoption found in the most
recent evidence located. The entry's "draft rules issued Dec 2025" description
matches an earlier, informal stakeholder draft and is not contradicted — just
worth re-checking adoption status next cycle.

## 3. Other entries

No currency issues were found for CA_SB53, CA_AB2013, TX_TRAIGA, KR_AI_BASIC,
VN_AI_LAW, JP_AI_ACT, TW_AI_BASIC, or TN_ELVIS beyond what's already captured.
KR_AI_BASIC's grace period is more precisely "at least one year from Jan 22,
2026" (i.e., into Jan 2027) rather than "through 2026" as the `tier_reason`
currently says — a very minor precision nit, low confidence, not actioned.
Vietnam's AI Law now has an implementing decree in force (Decree 142/2026/NĐ-CP,
effective May 1, 2026, three-tier risk classification, sandbox mechanism) —
consistent with, and a bit more detailed than, the existing entry; no edit
needed. Taiwan's MODA published its AI Risk Classification Framework v1.0 on Jul
7, 2026 — consistent with the entry's framing (still non-binding on private
parties directly).

## 4. Gap check — candidates not added (too early / not yet law)

- **Brazil PL 2338/2023** (comprehensive AI framework) — lower house fast-tracked
  298–154 on Dec 16, 2026; still needs a full Chamber vote and a return trip
  through the Senate. No Brazil entry exists in the dataset yet; worth adding
  once/if enacted.
- **China's comprehensive national AI law** — first NPC Standing Committee
  reading Dec 28, 2026 (today); not public text, not enacted.
- **California SB 27** (frontier-model compute limits) — reported in progress
  in early/mid-December 2026; not enacted.
- Connecticut SB 4/PA 26-64 is not a "new law" candidate but an amendment to the
  existing CT_CTDPA entry — see §2.

No other binding AI-specific laws or major voluntary frameworks enacted in the
last ~2 weeks worldwide were identified that fit the dataset's AI-only scope.

## 5. Sanity check

```
$ python3 test_engine.py
23 passed, 0 failed
```
Baseline, unchanged by this PR.

## 6. Changes applied in this PR

**None.** `data/laws.json` is unmodified. Rationale:
- No source-URL redirect could be mechanically confirmed, because the dead-link
  check itself could not run this cycle (§1) — there's nothing safe to swap in.
- No entry's `pending` tier has an effective date that has newly passed without
  already being correctly reflected (CO_ADMT and NY_RAISE are both still
  correctly `pending` for Jan 1, 2027; CT_CTDPA's passed date, Jul 1 2026, is
  already reflected as `verify`, not `pending`).
- Every substantive finding above (NY_RAISE, CT_CTDPA, UAE_AI, CN_AI, EU_AI_ACT)
  involves judgment calls about scope, wording, and which fields to touch, which
  the task scopes to recommendations rather than automated edits.

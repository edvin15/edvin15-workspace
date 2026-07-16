# LLM Council Transcript — Senior Living Placement: AI Voice Curated Intros

**Date:** July 16, 2026 (05:27 UTC)
**Decision counciled:** GO / NO-GO on a 2-week validation sprint for porting the Overtone/Boardy AI-voice curated-intro model into senior living placement.
**Context file:** `senior-placement-context.md` (workspace root)
**Prior related decision:** Verified coaching/course review platform — killed 2026-07-15 (see `council-transcript-20260715-213615.md`). Standing rule carried forward: pass thresholds must be real money collected or completed behavior, never verbal interest.

---

## The Original Question

> Council this: porting the AI-voice curated-intro model (Overtone/Boardy) into senior living placement — families complete an AI voice intake, communities pay per qualified intro or move-in, positioned against A Place for Mom's lead-blast model. Decision: GO / NO-GO on a 2-week validation sprint, and what the riskiest assumption and test should be. Council should also name the riskiest assumption and the cheapest 2-week test with a pass threshold in money collected or completed intakes — never verbal interest.

---

## The Framed Question (as given to all five advisors)

**Decision for the council: GO or NO-GO on committing the next 2 weeks to a validation sprint for an AI-voice curated-intro service in senior living placement.**

**The proposed model.** Port the Overtone/Boardy model (AI voice intake → 2-3 curated, double-opt-in introductions; no browsing, no directory) into senior living placement. Families complete an AI voice intake covering care needs, budget, geography, and personality. Senior living communities receive voice-verified family profiles and pay per qualified introduction or per move-in — priced against the ~$4-6K per placement they already pay the incumbent, A Place for Mom (APFM). The closest structural comp is Zoe Financial (vetted supply, curated prospects, success fees), not Overtone itself.

**Verified market facts (researched July 2026 — treat as given):**
- Overtone: $18M seed (FirstMark, Pace, Match Group), voice-forward AI curated matchmaking in dating, announced July 14, 2026. Validates the model in dating.
- Boardy: same model in professional networking. 166K+ users, 114K+ intros made, $100/mo Pro tier launched June 2026. That vertical is closed.
- A Place for Mom (incumbent): speaks with 700K families/yr, ~14K contracted communities, commission ≈ one month's rent (avg monthly cost $4,500-5,300). Under Senate Aging Committee investigation for steering families to facilities with documented violations; Washington Post found 37.5% of its "Best of Senior Living" award winners were cited for serious care violations; prior $6M TCPA settlement. Families report contact info sold to multiple facilities, 15-20 calls/day, inappropriate matches.
- APFM avoids referring Medicaid-funded families; ~40% of placed families pay ~$1,000/mo more than budgeted (Senate letter).
- Operators openly complain APFM leads are unqualified; billing/attribution disputes are common.
- Regulation: CA requires placement-agency licensing; AZ, CO, WA, MD require compensation disclosure. Two-party recording consent in BC/CA/WA.
- Competition: no funded AI-voice curated-intro player found in this vertical. Olera (NIH-funded) is closest — 25-family pilot planned for 2026, pre-launch. Inspiren ($155M) and Sensi AI ($45M) are operations-side, not placement.
- Adjacent verticals already killed in prior research: financial advisor matching (crowded), dating (Overtone etc.), professional networking (Boardy).

**Operator context:** Solo founder. Full-stack (React/Supabase/Vercel/Claude API) with production voice-agent experience (Retell/ElevenLabs/Twilio) — can ship the intake agent in days. Based in Vancouver BC; can pilot in BC or a US metro. No team, no outside capital. Needs a sales motion one person can run.

**Known open risks:** (1) family-side demand CAC is the presumed kill-risk — APFM owns SEO/brand, discharge planners compliance-blocked, care managers anti-commission; candidate channels are AI-answer-engine content and elder-law attorneys; (2) unknown voice-intake completion rate for stressed families; (3) attribution/billing fights on per-move-in fees; (4) solo GTM limited to independent communities; (5) Senate may object to the commissioned-referral model itself; (6) thousands of mom-and-pop placement agents already do curated intros manually.

**Founder history:** Killed the previous idea (verified coaching-review platform) after a council run on 2026-07-15. Standing rule: validation pass thresholds must be denominated in real money collected or completed behavior — never verbal interest, sign-ups, or waitlist emails.

**The council must deliver:** (1) GO / NO-GO on the 2-week sprint; (2) the single riskiest assumption; (3) the cheapest 2-week test of that assumption with a pass threshold in money collected or completed intakes.

---

## Advisor Responses (Round 1 — independent, parallel)

### The Contrarian

**NO-GO.**

The brief refutes itself and nobody's noticing. APFM carries two decades of documented scandal — Senate investigation, WaPo exposé, TCPA settlement, 15-20 spam calls a day — and *still* reaches 700K families a year. That's the market announcing that match quality doesn't win this category. A family in a 72-hour crisis takes the first competent-sounding human who calls back. This is a distribution business wearing a matching-product costume, and you're proposing to out-distribute a brand monopoly solo, with no capital, while locked out of chains, discharge planners, and care managers.

The Overtone comp is fake. Dating users are repeat, recreational, AI-curious. Your buyer is a 58-year-old daughter in a hospital corridor — one transaction, never again, the least robot-tolerant customer alive, in the one vertical where the human *is* the product (mom-and-pop agents already do curated intros with empathy and local tours). And the unnamed flaw: your intake records health disclosures about a third party — the mother, who never consented — in two-party-consent jurisdictions, then sells that profile to facilities. The "voice-verified profile" is a privacy liability, not an asset. Risk 5 finishes it: the Senate objects to commissioned referral itself; you'd build a cleaner version of the thing under investigation.

**Riskiest assumption:** that a crisis-stage family will complete a deep AI voice interview about a parent's decline *and act on its intros*, rather than taking the first human who answers.

**Cheapest test (if the council overrules me):** ~$750 crisis-keyword ads in one metro straight to the agent, isolating behavior from CAC. Pass only if ≥5 families complete full intakes AND accept a double-opt-in intro within 72 hours, AND ≥2 independent communities pay a $500 refundable deposit *before seeing any lead*. Signed success-fee contracts count as nothing — they're waitlist emails with signatures.

### The First Principles Thinker

You're asking the wrong question. The decision is framed as "validate an AI-voice curated-intro service," but the AI voice intake is the *least* risky component — you have production voice-agent experience; it needs zero validation. Never spend a sprint testing the thing you already know you can build.

Strip to first principles: APFM's sins are not execution failures. They are the equilibrium of its payment structure. When facilities pay per move-in, the family is inventory, not the customer — and the family transacts once while the facility is the repeat buyer, so every such marketplace drifts toward supply. Rationing to 2-3 curated intros doesn't change who you work for. Your comps dodge this: Overtone has no conflicted payer; Zoe's supply is fiduciary-regulated with verifiable records. Senior living has neither safeguard. Risk #5 isn't one risk among six — it's the whole question.

**1. Verdict: NO-GO on the sprint as scoped. GO on a re-scoped 2-week sprint that tests the revenue structure, not the intake.**

**2. Riskiest assumption:** that "not-APFM" as a value proposition can coexist with APFM's revenue model — i.e., that someone other than the facility will pay for placement. If only facilities pay, you are building a transparent version of a structurally conflicted model, under active Senate scrutiny.

**3. Cheapest test:** pure concierge, no code, one metro. Source 15 families via elder-law attorneys and caregiver groups; offer a human-curated, conflict-free shortlist of 3 communities within 48 hours for a $250 upfront fee. **Pass: 3+ families pay real money.** If zero pay and your only fallback is facility-paid fees, that's not a pivot — by yesterday's standing rule, it's a kill.

### The Expansionist

**GO — and stop calling this a dating-app port. That framing undersells it by an order of magnitude.**

What everyone else will miss: this isn't a placement-referral business. It's a shot at owning the intake layer of the senior-transition economy at the exact moment the incumbent is being publicly dismembered. Wounded monopolies with 700K families/yr of demand, Senate investigations, and WaPo exposés are market-clearing events — they don't repeat.

The wedge is bigger than the $4-6K placement fee. A completed voice intake (care needs, budget, geography, personality) sits adjacent to the entire transition wallet: the parent's home sale (a $20-30K commission event attached to nearly every placement), home care, elder law, Medicaid planning, movers, hospice. Zoe Financial is the right comp precisely because Zoe grew from curated intros into the transaction layer. Same path here. And the Medicaid families APFM refuses to touch are an entire ignored segment and a trust engine no competitor can cheaply copy. The AI-answer-engine channel is an unowned land grab: APFM owns Google; nobody yet owns "ask ChatGPT where to place Mom." First cited metro-level source wins default status. Voice is demographically perfect — 55-year-old daughters and 80-year-old parents are exactly who prefer talking to typing.

**Riskiest assumption:** not CAC — distribution has multiple solves. It's that a stressed daughter will complete a deep voice conversation with an AI about her mother's decline. Every layer of the upside stacks on that completed intake.

**Cheapest 2-week test:** ship the agent in 3 days; spend ≤$750 in one metro (caregiver communities, 3 elder-law firms); simultaneously pitch 5 independent communities a $500 refundable deposit for first qualified intro. **Pass: ≥10 stranger-completed full intakes at ≥50% completion, plus ≥1 deposit collected.**

### The Outsider

Reading this cold, one thing jumps out that the insider framing buries: **you are proposing to rebuild the company under Senate investigation, with a friendlier voice.** APFM's sin isn't bad execution — it's that facilities pay the referrer, so the referrer works for facilities while posing as the family's advocate. Your model keeps that exact payment structure. A sharp daughter will ask "who pays you?" and your answer is APFM's answer.

Worse: at solo-pilot scale, "curation" is fiction. If you sign 6-10 independent communities in one metro, your "2-3 curated intros" means routing families to whichever of your six customers fits least badly. That's not matchmaking, it's steering with extra steps — and unlike dating, this buyer doesn't want a mysterious shortlist. Placing your mother is a one-shot, guilt-laden, diligence-heavy decision. People tour, compare, verify. "No browsing" removes the thing a diligent family most wants. The Overtone comp is seductive to a founder and irrelevant to this user.

**Deliverables:**

1. **GO** on the 2-week sprint — but pointed at trust, not tech. You can ship the agent in days; that was never the question.

2. **Riskiest assumption:** not CAC. It's that a family in crisis will complete a deep AI interview about their mother's decline with an unknown brand, then accept a no-browse shortlist drawn from facilities that pay you. If that dies, channels don't matter.

3. **Cheapest test:** ship the intake in one metro, drive stranger traffic (small paid spend plus 2-3 attorney referrals). Pass = 10 strangers complete the full intake, AND at least 3 families pay a refundable $99-149 for the curated shortlist — family-paid, which is the only version of this an ordinary person would trust anyway. Zero paying families = the model, not the market, is the problem.

### The Executor

GO. This is the rare sprint where every test is runnable by one person in 14 days for under $1,500 — and you can ship the intake agent by Wednesday, so the sprint is really a funnel-and-sales test. Here's Monday morning.

**Days 1-3:** Ship the voice intake (Retell + Twilio — you've built this before). Pilot in Phoenix, not BC: no placement license required (only fee disclosure), one-party recording consent, big independent-community supply. Do not pilot in BC/WA/CA — you'd burn the sprint on consent and licensing plumbing.

**Days 1-5, parallel:** Build a list of 60 independent, non-chain assisted living and board-and-care communities in metro Phoenix. Write the 90-second pitch: "Voice-verified family profile — care needs, timeline, and real budget confirmed. $2,750 per move-in, roughly half of APFM. You only receive families who opted into you specifically."

**Days 4-14, family side:** $600 on long-tail Google Ads ("assisted living for mom with dementia Phoenix cost") plus local caregiver Facebook groups, driving straight into the voice intake. No landing-page waitlist — that's banned by your own rule.

**Days 4-14, operator side:** 15 cold calls a day. Ask for a signed agreement plus a $250 refundable deposit credited against the first placement fee.

**Riskiest assumption:** not operator willingness — they already pay a vendor they hate; that's a phone-labor problem. It's whether a stressed adult daughter, arriving cold from an ad, completes a 15-minute AI voice conversation about her mother's decline. Zero completed intakes means zero business, and no amount of hustle routes around it.

**Pass thresholds:** (a) ≥10 completed family intakes at ≤$75 blended CAC, and (b) ≥2 operator deposits actually collected. Miss either one — kill it, same as yesterday.

---

## Peer Reviews (Round 2 — anonymous)

**Anonymization mapping (revealed):** Response A = The Executor · Response B = The Contrarian · Response C = The Outsider · Response D = The Expansionist · Response E = The First Principles Thinker

### Review by The Contrarian

**1. Strongest: E.** It refuses to spend a sprint validating the one component already known to work, and targets the root cause: who pays. No-code, fastest path to a money signal. C is close behind — "six customers means steering with extra steps" is the sharpest single observation here, and C independently converges on family-paid; that convergence matters. E's flaw: "intake needs zero validation" conflates *buildable* with *completable*.

**2. Biggest blind spot: D.** Pre-validation TAM stacking ("transition wallet," home-sale commissions), "distribution has multiple solves" asserted without naming one, the weakest bar in the set (one refundable deposit; "50% completion" with no denominator), and zero engagement with the conflicted-payer problem B/C/E all identified. It's rebuilding APFM with better narration.

**3. All five missed two things.** (a) Funnel arithmetic: APFM bids senior-living keywords to $10-30 CPC. $600-750 buys ~30-60 clicks, so "≥10 completed 15-minute intakes" demands ~20-30% cold-click-to-completion. A miss is uninterpretable — underpowered test, false kill. (b) "Refundable deposit" is not money collected; it's verbal interest in an escrow costume. Only nonrefundable payment honors the standing rule. Bonus: voice intake can't verify assets — "unqualified leads" isn't solved, just re-costumed.

### Review by The First Principles Thinker

**1. Strongest: E.** It asks the first-principles question the brief buries: what is actually unvalidated? Not the voice intake — the founder ships those for a living — but whether anyone other than the conflicted payer will fund placement. APFM's pathologies are the equilibrium of facility-paid referral, so a "cleaner APFM" re-derives the same equilibrium. E's no-code concierge test isolates that structural unknown for near-zero cost. C sees the same conflict but still spends the sprint shipping the agent; E deletes the unnecessary build entirely.

**2. Biggest blind spot: D.** It stacks speculative upside (transition wallet, home-sale commissions, answer-engine land grab) on the untested base while keeping APFM's exact payment structure — the wound that makes the monopoly "wounded." You only inherit a market-clearing event if you don't share the incumbent's flaw. And its pass bar (one refundable deposit) is the weakest offered.

**3. All five missed:** the revenue event cannot occur inside the sprint. Move-ins take 30-90 days and attribution is disputed, so every threshold is a proxy — and most proxies are *refundable* deposits: parked money, which the standing rule's spirit treats as verbal interest with escrow. Pre-commit gate 2 now (deposit converts to a kept placement fee within 60 days), or a gate-1 "pass" decides nothing.

### Review by The Outsider

**1. Strongest: C.** It is the only response that evaluates this the way the actual buyer would. A diligent daughter asks "who pays you?" (APFM's answer), wants to tour and compare (no-browse deletes that), and can smell that a "curated" shortlist drawn from six paying communities is steering with extra steps. Its test covers both live risks at once — stranger completion behavior AND family-paid money. B's third-party-consent point (recording Mom's health data without Mom's consent, then selling it) is the sharpest single observation in the round.

**2. Biggest blind spot: D.** Transition-wallet, Medicaid trust engine, answer-engine land grab — upside stacked on zero validated behavior by a solo founder with no capital. "Distribution has multiple solves" is asserted, never shown. It alone never addresses the payment conflict B, C, and E converge on, and its pass bar (one refundable deposit) is the weakest offered.

**3. What all five missed.** First: refundable deposits (A, B, D — and C's refundable fee) violate the standing rule's spirit; money the payer expects back is a signed LOI in costume. Only E's upfront fee clearly complies. Second: nobody mystery-shopped the real incumbent. Call three mom-and-pop agents as a family — two hours, $0. If the free human version is good, no threshold matters.

### Review by The Executor

**1. Strongest: A.** It's the only plan runnable as written. Phoenix site-selection dissolves the licensing/consent drag others hand-wave, the schedule is day-by-day, both sides run in parallel, and thresholds (10 intakes at ≤$75 CAC, 2 deposits collected) are countable on Friday of week 2. Contrast E: "don't test what you can build" is smart, but sourcing 15 crisis families via cold elder-law attorneys in 14 days isn't executable — those referral relationships take longer than the sprint.

**2. Biggest blind spot: D.** The transition-wallet, Medicaid, and answer-engine upside is unexecutable solo in 14 days and unfalsifiable at any stated budget — content channels don't even index that fast. Its operator bar (≥1 deposit, n=1) is the weakest offered. Vision stacked on the thinnest test.

**3. All five skipped the funnel arithmetic.** Senior-living keywords run $15-30+ CPC — APFM bids them. $600-750 buys ~25-50 clicks; at plausible click→call rates, 10 completed intakes may be arithmetically impossible, so tests fail on budget, not demand. Add ad-account verification and new-Twilio-number spam labeling eating days 1-4. And every proposed deposit is *refundable* — money borrowed, not collected. The standing rule demands non-refundable fees; C came closest.

### Review by The Expansionist

**1. Strongest: C.** It alone fuses the two real risks into one runnable sprint — the behavioral risk (will a stranger in crisis complete the intake) and the structural risk (who pays) — converting E's correct payment-structure critique into a GO instead of a stall. Its "curation is fiction at six communities" observation is the sharpest line on the page, and family-paid $99-149 is priced for reality where E's $250 isn't.

**2. Biggest blind spot: A.** Flawless logistics, zero contact with the conflict-of-interest problem three other responses flag. Its pass condition — facility deposits — could green-light a structurally doomed model: the sprint "passes" while the trust question goes untested. (B is close behind: it reads APFM's persistence as proof quality can't win, but captive demand during a channel shift is precisely when distribution reshuffles — and it writes off the Medicaid segment upside entirely.)

**3. All five missed two things.** First, the council's payer split (A/D facility-paid vs. C/E family-paid) is itself testable: run both arms in the same metro for the same $750 and let collected money pick the business model. Second, public state inspection/citation data as the curation backbone — it answers "curation is fiction," defuses the steering charge, and is exactly the citable content the AI-answer-engine channel rewards.

---

## Chairman's Synthesis

## Where the Council Agrees

**The technology is not the question.** All five advisors — including both NO-GO votes — agree the voice agent is shippable in days by this founder and needs zero validation. Any sprint that spends its 14 days proving the intake can be *built* is wasted. The sprint tests behavior and money, or it tests nothing.

**The riskiest assumption is on the family side, and four of five name the same one:** whether a crisis-stage adult daughter, arriving cold with no brand trust, will complete a deep AI voice interview about her mother's decline. Nobody believes operator willingness is the top risk — operators already pay a vendor they hate.

**Facility-paid referral is APFM's disease, not its symptom.** The Contrarian, the Outsider, and the First Principles Thinker each independently derived the same structural point: when facilities pay per move-in, the family becomes inventory, and "curated" collapses into "steering with extra steps." Peer review then flagged the two advisors who ignored this (the Executor and the Expansionist) for exactly that omission. Three independent derivations plus two flagged silences is the strongest convergence in the round.

**The Expansionist's response was unanimously rated the weakest.** All four of its external reviewers named it the biggest blind spot: transition-wallet and answer-engine upside stacked on zero validated behavior, "distribution has multiple solves" asserted without naming one, and the softest pass bar offered (one refundable deposit). Notably, three advisors ranked their own anonymized response strongest; strip the self-votes and the peer endorsement concentrates on the First Principles Thinker (the payment-structure gate) and the Outsider (fusing behavior and payment into one test). The synthesis below leans on those two.

**Everyone honors the kill discipline in intent** — thresholds in completed behavior or money, one metro, under $1,500, decidable by Friday of week two. Execution of that intent was flawed, which peer review caught (below).

## Where the Council Clashes

**What the sprint should test.** The Executor tests the funnel and operator sales; the First Principles Thinker tests only who pays; the Outsider fuses both; the Contrarian says test nothing. Underneath is the real dispute: is facility-paid disqualified *a priori* (structure determines behavior — you'd rebuild APFM with better narration), or is it an empirical question (the Expansionist's review: run both payer arms and let collected money decide)? Reasonable advisors disagree because one side reasons from structure, the other from evidence — and only one of those can be settled in 14 days.

**What the wounded monopoly means.** The Expansionist reads Senate investigation plus 700K families/yr as a market-clearing event that won't repeat. The Contrarian reads the same facts inverted: two decades of documented scandal *without* losing the market proves match quality doesn't win this category — distribution does. The Expansionist's rebuttal has teeth: captive demand during a channel shift (AI answer engines) is precisely when distribution reshuffles. Both readings fit the facts; only stranger behavior settles it.

**Voice AI for this buyer.** Demographically perfect (daughters and elders prefer talking to typing) versus "the least robot-tolerant customer alive, in the one vertical where the human is the product." The Overtone comp is either validation or founder-flattering irrelevance. No data exists — which is exactly why four of five made it the riskiest assumption rather than an input.

**Build versus concierge.** The Executor's review lands a real blow on the First Principles plan: sourcing 15 crisis families through cold elder-law attorneys in 14 days is not executable. But the First Principles critique of the Executor also lands: a plan whose pass condition is facility deposits can "pass" while the trust question goes untested. Neither plan survives intact; the synthesis takes the Executor's logistics and the First Principles money gate.

## Blind Spots the Council Caught

1. **Refundable deposits are not collected money.** Four of five reviews caught this independently: nearly every original threshold — the Executor's, the Contrarian's, the Expansionist's operator deposits, even the Outsider's family fee — was refundable, i.e., a signed LOI in an escrow costume. Under the standing rule, only non-refundable payment counts. This invalidates most of the round's original pass bars.
2. **The funnel arithmetic doesn't close.** The Contrarian and the Executor independently flagged it: APFM bids senior-living keywords to $10-30 CPC, so $600-750 buys roughly 25-60 clicks — making "10 completed 15-minute intakes" potentially arithmetically impossible via paid search alone. A miss would be a false kill. Add the Executor's ops trap: ad-account verification and fresh-Twilio-number spam labeling can eat days 1-4.
3. **The revenue event cannot occur inside the sprint.** Move-ins land 30-90 days out and attribution is disputed, so every week-two threshold is a proxy. Gate 2 must be pre-committed now or a gate-1 "pass" decides nothing.
4. **Nobody mystery-shopped the incumbent.** Calling three mom-and-pop agents as a family costs two hours and zero dollars. If the free human version is excellent, no threshold matters.
5. **The third-party consent problem.** The intake records health disclosures about the mother — who never consented — then shares that profile with facilities. In two-party states a legal problem; everywhere a trust problem. The "voice-verified profile" is a liability until consent is designed in.
6. **The payer split is itself testable** (two arms, same metro, same budget), and **public state inspection data can be the curation backbone** — which answers "curation is fiction at six customers" and defuses the steering charge.
7. **Voice can't verify assets** — "qualified lead" must not overclaim to operators, or you re-create the attribution disputes you're selling against.

## The Recommendation

**GO — on a re-scoped 2-week sprint.** Not the sprint as originally framed (a facility-paid funnel test), and not a pure no-code concierge (unexecutable sourcing). The majority is GO; the dissents are, on inspection, arguments about *which model* to test — the Contrarian's best points (third-party consent, Senate hostility to commissioned referral) both cut against facility-paid and toward the family-paid design this sprint centers. Total exposure: 14 days and under $1,500. That option is worth buying.

**The single riskiest assumption:** that a family in crisis will treat an intermediary they met an hour ago as their advocate — concretely, that a stressed daughter will complete a deep AI voice intake about her mother's decline *and then pay real money for a no-browse curated shortlist*, rather than defaulting to the first free, competent-sounding human who calls back. That compound behavior is where the majority's completion risk and the minority's who-pays risk meet, and every layer of upside stacks on it.

**The cheapest 2-week test.** Pilot in metro Phoenix (one-party consent, disclosure-only regulation, deep independent supply — not BC/WA/CA). Days 1-3: ship the intake (Retell/Twilio; pre-warm the phone number and ad account on day 1). The intake opens with recorded-call consent, an explicit "who pays us" disclosure, and profile-sharing only with communities the family approves. Family traffic via blended cheap channels — long-tail search, caregiver Facebook groups — ~$750, to fix the CPC arithmetic; instrument intake *starts* versus *completions* so a miss attributes correctly. Shortlists are drawn from the full Phoenix market ranked on state inspection records — payment never buys inclusion; that is the anti-APFM mechanic. In parallel, the Executor's cold-call arm: 60 independent communities, $2,750 per move-in, asking for a **non-refundable** $250 onboarding fee credited against the first placement.

**Pass thresholds (non-refundable money or completed intakes only):**
- **Gate A (behavior):** ≥10 stranger-completed full voice intakes. If fewer than ~25 intakes are even *started*, the kill files under distribution, not demand — record which, because either kills a solo, uncapitalized founder.
- **Gate B (family money — primary):** ≥3 families pay a **non-refundable $149** for the curated shortlist.
- **Gate C (operator money — secondary, non-gating):** ≥2 communities pay the **non-refundable $250** fee.
- **Decision rule, pre-committed now:** Pass = A **and** B. If A passes but B is zero, **kill even if C passes** — facility-only money means you have rebuilt APFM's conflict under active Senate scrutiny, and by yesterday's standing rule that is a kill, not a pivot. **Gate 2, also pre-committed now:** within 60 days, at least one family fee converts to a completed double-opt-in tour and at least one operator payment converts to a kept, undisputed placement-linked fee — otherwise the gate-1 pass is void.

## The One Thing to Do First

Before writing a line of code — today — mystery-shop the incumbents: call A Place for Mom and three mom-and-pop Phoenix placement agents as a daughter with a scripted scenario (mother with early dementia, $4,500/month, three-week timeline). Two hours, zero dollars. You will hear what the free human alternative actually delivers, whether anyone answers "who pays you?" honestly, and exactly what your $149 has to beat. If those calls reveal an excellent, trustworthy free human product, you will have found the cheapest kill in this company's history — and if they reveal the steering and spam the exposés describe, every ad, script, and pitch in the sprint gets written from that tape.

---

*Generated by the llm-council skill on July 16, 2026. Report: `council-report-20260716-052727.html`.*

# CLAUDE.md

## Idea log

### Verified coaching/course review platform — KILLED (2026-07-16)

"Verified Trustpilot for the $10K coaching program space": a review platform tying reviews to proof of purchase/completion, pitched by a solo founder (React/Supabase/Vercel/Claude API) hunting their next business.

**Status: not worth pursuing. Do not resurrect this idea without a new, concrete reason to revisit it.**

Run through the `llm-council` skill (see `council-output/council-report-20260715-213615.html` and `council-transcript-20260715-213615.md` for full reasoning). Summary of why it was killed:

- The closest real analog (SwitchUp/Course Report for coding bootcamps, a comparable $10-20K price point) took over a decade to become a modest lead-gen business, not a venture outcome — and bootcamps have a *cleaner* verification signal (LinkedIn-confirmed enrollment) than coaching's fuzzy, self-reported "completion."
- The core verification mechanism was never made concrete and has a structural bind: it either requires coach cooperation (which selects out exactly the bad actors the platform is meant to expose) or buyer self-report (which is as gameable as the fake-review problem it's meant to solve).
- Peer review surfaced a risk none of the advisors raised solo: the platform's own legal exposure (publishing "verified" negative reviews about litigious coaches) may be a bigger near-term risk than the coaches' FTC exposure.
- No evidence was gathered that unmet demand exists — buyers of $10K+ coaching are usually already inside a coach's sales funnel before they buy, unlike bootcamp buyers who comparison-shop; Reddit/Google/Trustpilot may already satisfy "is this a scam" search behavior for free.
- Council verdict: don't build the platform. If ever revisited, the green-light test is a 1-2 week concierge test (hand-collect 15-20 verified reviews, pitch coaches on a paid badge/embed or claimed-profile fee) with a pass threshold of **real money collected** — not verbal interest, sign-ups, or waitlist emails.

### Senior living placement — AI voice curated intros — GO, RE-SCOPED SPRINT (2026-07-16)

Porting the Overtone/Boardy AI-voice curated-intro model into senior living placement, against A Place for Mom's lead-blast model. Full brief in `senior-placement-context.md`; council run in `council-output/council-report-20260716-052727.html` and `council-transcript-20260716-052727.md`.

**Status: GO on a re-scoped 2-week validation sprint (metro Phoenix, ≤$1,500) — NOT the original facility-paid funnel test.** Council split 3 GO / 1 GO-re-scoped / 1 NO-GO; the chairman re-scoped because a facility-paid-only test could "pass" while rebuilding APFM's structural conflict (facilities pay the referrer → family becomes inventory) under active Senate scrutiny.

- **Riskiest assumption:** a family in crisis will complete a deep AI voice intake about a parent's decline AND pay real money for a no-browse curated shortlist, rather than defaulting to the first free, competent-sounding human who calls back.
- **Re-scope mechanics:** family-paid trust is the primary gate; shortlists drawn from the full metro ranked on public state inspection data (payment never buys inclusion); intake opens with recorded-call consent + "who pays us" disclosure; refundable deposits count as nothing (four of five peer reviews flagged them as "verbal interest in an escrow costume").
- **Pre-committed pass gates:** (A) ≥10 stranger-completed voice intakes, instrumenting starts vs completions so a miss attributes to distribution vs demand; AND (B) ≥3 families pay a non-refundable $149 for the shortlist. Operator money (C: ≥2 communities pay a non-refundable $250 onboarding fee) is secondary and non-gating — if A passes and B is zero, kill even if C passes. Gate 2 (60 days): ≥1 family fee converts to a completed double-opt-in tour and ≥1 operator payment converts to a kept, undisputed placement-linked fee, else the gate-1 pass is void.
- **First action before any code:** mystery-shop A Place for Mom + three mom-and-pop Phoenix placement agents as a family (scripted scenario: mother with early dementia, $4,500/mo, three-week timeline). If the free human alternative is excellent, that's the cheapest kill available.
- Do not pilot in BC/WA/CA (two-party consent / licensing burn); Phoenix is one-party consent, disclosure-only regulation, deep independent supply.

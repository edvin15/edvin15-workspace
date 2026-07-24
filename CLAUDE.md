# CLAUDE.md

## Idea log

### Canadian AI bookkeeping for online sellers — CONDITIONAL GO (2026-07-24)

"Done-for-you AI bookkeeping for Canadian businesses with platform payouts": AI categorizes/reconciles and applies GST/HST/PST/QST, a Canadian CPA reviews only flagged items and signs the close, $149–299/mo, anti-Bench data-portability guarantee.

**Status: proceed, but only with months 0–4 rebuilt. The original 95%-auto-categorization gate is void — never use it as the go/no-go.**

Run through the `llm-council` skill (see `council-output/council-report-20260724-005914.html` and `council-transcript-20260724-005914.md` for full reasoning). Summary:

- Market validated — the demand question that killed the coaching idea doesn't exist here: Canadians already pay $300–700/mo for this exact job, and Canadian sales-tax complexity (GST/HST, BC/SK/MB PST, QST, marketplace-facilitator rules) is genuinely underserved. All 5 advisors said some form of "test it."
- But the plan gated on the wrong thing: 95% accuracy graded by a founder with no bookkeeping background is "a mirror, not a gate," and a regression from the real-money bar set on 2026-07-15.
- The CPA is the product, not a component (voted strongest diagnosis 5/5 in peer review): unstaffed, unpriced, unrecruited — and marketing "a CPA signs your close" may trigger provincial firm-registration/licensing. This may be a regulated accounting firm with a software front-end, not a SaaS.
- **Rebuilt month 0–4 gate — all three or kill:** (1) ≥5 Canadian sellers paying ≥$149/mo in real cleared charges by week 10 (teardown offer posted week 1; no free pilots); (2) a named CPA/registered firm committed in writing (LOI with per-close fee) within 30 days, plus written confirmation of the required provincial structure; (3) measured review-minutes per client-month over ≥3 consecutive closes implying ≥70% gross margin, with accuracy graded by an independent contract bookkeeper (~$500/mo), never the founder.
- **First action:** pitch 10 licensed Canadian CPAs on "AI-prepared close, you review flagged items and sign, $X per close." No CPA willing to attach their licence within 30 days = the done-for-you shape is dead as designed (fallback: sell the engine to accounting firms, or kill).
- Build notes: buy A2X/Link My Books for settlement plumbing, build only the categorization/flagging/provincial-tax layer; E&O insurance and engagement-letter wind-down terms before any filing — this test has a liability tail (stranded clients mid-tax-year, amended returns), so the kill protocol is part of the gate.
- Open questions logged, not resolved: moat vs. Intuit (QuickBooks Live assisted tier already sold in Canada ~$59/mo; US full-service $300–700/mo), no open banking in Canada (bank-feed fragility), micro-seller churn/LTV at $149–299, and whether the category is venture-backable at all post-Bench — treat the month-18 raise as an option, not the endpoint.

### Verified coaching/course review platform — KILLED (2026-07-16)

"Verified Trustpilot for the $10K coaching program space": a review platform tying reviews to proof of purchase/completion, pitched by a solo founder (React/Supabase/Vercel/Claude API) hunting their next business.

**Status: not worth pursuing. Do not resurrect this idea without a new, concrete reason to revisit it.**

Run through the `llm-council` skill (see `council-output/council-report-20260715-213615.html` and `council-transcript-20260715-213615.md` for full reasoning). Summary of why it was killed:

- The closest real analog (SwitchUp/Course Report for coding bootcamps, a comparable $10-20K price point) took over a decade to become a modest lead-gen business, not a venture outcome — and bootcamps have a *cleaner* verification signal (LinkedIn-confirmed enrollment) than coaching's fuzzy, self-reported "completion."
- The core verification mechanism was never made concrete and has a structural bind: it either requires coach cooperation (which selects out exactly the bad actors the platform is meant to expose) or buyer self-report (which is as gameable as the fake-review problem it's meant to solve).
- Peer review surfaced a risk none of the advisors raised solo: the platform's own legal exposure (publishing "verified" negative reviews about litigious coaches) may be a bigger near-term risk than the coaches' FTC exposure.
- No evidence was gathered that unmet demand exists — buyers of $10K+ coaching are usually already inside a coach's sales funnel before they buy, unlike bootcamp buyers who comparison-shop; Reddit/Google/Trustpilot may already satisfy "is this a scam" search behavior for free.
- Council verdict: don't build the platform. If ever revisited, the green-light test is a 1-2 week concierge test (hand-collect 15-20 verified reviews, pitch coaches on a paid badge/embed or claimed-profile fee) with a pass threshold of **real money collected** — not verbal interest, sign-ups, or waitlist emails.

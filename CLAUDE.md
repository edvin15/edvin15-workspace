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

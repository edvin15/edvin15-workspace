# Senior Living Placement — AI Voice Curated Intros (Council Context)

Context file for an llm-council run on 2026-07-16. Prepared by a solo founder
evaluating their next business. The sections below are the decision framing,
verified market research, operator constraints, and known open risks. Treat
"Verified market facts" as given; attack or extend everything else.

# COUNCIL CONTEXT: Senior Living Placement — AI Voice Curated Intros

## Decision under review
GO / NO-GO on a 2-week validation sprint for porting the Overtone/Boardy
model (AI voice intake → 2-3 curated double-opt-in introductions, no
browsing) into senior living placement. Families complete an AI voice
intake (care needs, budget, geography, personality). Communities receive
voice-verified family profiles and pay per qualified intro or per move-in
— priced against the ~$4-6K/placement they already pay A Place for Mom.
Closest structural comp is Zoe Financial (vetted supply, curated
prospects, success fees), not Overtone itself.

## Verified market facts (researched July 2026 — treat as given)
- Overtone: $18M seed (FirstMark, Pace, Match Group), voice-forward AI
  curated matchmaking, announced July 14 2026. Validates the model in dating.
- Boardy: same model in professional networking. 166K+ users, 114K+
  intros made, $100/mo Pro tier launched June 2026. That vertical is closed.
- A Place for Mom (incumbent): speaks with 700K families/yr, ~14K
  contracted communities, commission ≈ one month's rent (avg monthly cost
  $4,500-5,300). Under Senate Aging Committee investigation for steering
  families to facilities with documented violations; Washington Post found
  37.5% of its "Best of Senior Living" award winners were cited for serious
  care violations; prior $6M TCPA settlement. Families report contact info
  sold to multiple facilities, 15-20 calls/day, inappropriate matches.
- APFM avoids referring Medicaid-funded families; ~40% of placed families
  pay ~$1,000/mo more than budgeted (Senate letter).
- Operators openly complain leads are unqualified; billing/attribution
  disputes with APFM are common.
- Regulation: CA requires placement-agency licensing; AZ, CO, WA, MD
  require compensation disclosure. Two-party recording consent in BC/CA/WA.
- Competition: no funded AI-voice curated-intro player found in this
  vertical. Olera (NIH-funded) is closest — 25-family pilot planned for
  2026, pre-launch. Inspiren ($155M raised) and Sensi AI ($45M) are
  operations-side (monitoring/staffing), not placement.
- Adjacent verticals killed in prior research: financial advisor matching
  (SmartAsset $30-250+/lead, Zoe, Datalign — crowded), dating (Overtone,
  Ditto, Date Drop), professional networking (Boardy).

## Operator context (evaluate GTM feasibility against this only)
Solo founder. Full-stack (React/Supabase/Vercel/Claude API) + production
voice-agent experience (Retell/ElevenLabs/Twilio) — can ship the intake
agent in days. Based Vancouver BC; can pilot in BC or a US metro. No
team, no outside capital. Needs a sales motion one person can run.

## Known open risks (attack or extend these)
1. Family-side demand CAC is the presumed kill-risk. APFM owns SEO/brand.
   Paid ads arithmetic likely fails at small budget. Hospital discharge
   planners are compliance-blocked from referring to commissioned agents;
   geriatric care managers are fee-based and ideologically anti-commission.
   Candidate channels: AI-answer-engine referral (structured metro-level
   content cited by ChatGPT/Claude/Gemini — new, unowned channel), and
   elder-law / estate attorneys as a human referral path.
2. Intake completion rate unknown: will a stressed adult daughter complete
   a deep voice conversation with an AI about her mother's decline?
3. Attribution/billing fights on per-move-in fees (same disputes APFM has).
4. Chains sign referral agreements at corporate; solo GTM is limited to
   independent communities — shrinks the pilot pool.
5. Senate objection may be to the commissioned-referral model itself, not
   just APFM's execution — "transparent version of a conflicted model" may
   still be a regulatory target.
6. Thousands of local mom-and-pop placement agents already do "curated
   intros" manually — differentiation must survive that comparison.

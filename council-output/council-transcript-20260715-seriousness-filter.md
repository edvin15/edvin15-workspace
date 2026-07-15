# LLM Council Transcript

**Date:** 2026-07-15
**Topic:** Co-founder connection product whose wedge is SERIOUSNESS FILTERING (not matching)

---

## Original Question (as brought by the user)

> A co-founder connection product whose wedge is SERIOUSNESS FILTERING, not matching. The problem: on YC Co-Founder Matching and Founders.com, the pool is polluted with half-in founders — profiles inactive for 5, 10, 15+ days. Serious searchers waste effort messaging ghosts. Concept: a pool restricted to founders who are actively, currently searching — verified by behavior, not self-report. Mechanisms to stress-test: activity decay (72h inactive = hidden), weekly re-commitment check-ins, response-time requirements, small paid membership, or application + cohort model. Mutual opt-in stays; ghosts are removed. Optional local Vancouver in-person layer.
>
> Context: solo founder, Vancouver BC, full-stack (React/Supabase/Vercel/Claude API), no active ventures. Stakes: 2–3 months build if wrong. Kill-or-commit verdict requested. End on the green-light test: the one assumption that must be true, a 1–2 week test, pass threshold as money collected — never verbal interest.

## Landscape Research (web search, July 2026)

- **YC CFM**: free, 100k+ matches facilitated, vets founders, shows last-active status but does NOT hard-gate on activity. Median time-to-match ~100 days; some pairs 9+ months. A completely free product; profiles not public.
- **CoffeeSpace**: Hinge-like cofounder app. Already ships anti-ghosting reminder features ("friendly reminders when it's your turn to reply"). Users STILL complain "many profiles seem inactive." Small — ~2.2k downloads/month.
- **Bumble**: 24h expiring matches — proven liveness mechanic at consumer scale; forces prompt action, discourages ghosting.
- **The League**: application + waitlist (months long), matches expire ~3 weeks — exclusivity/scarcity model.
- **StartuPage / On Deck**: already position on "verified data" / "curated, vetted talent pools" of serious founders.

## Framed Question (given to all 5 advisors)

> DECISION: Should a solo full-stack founder (Vancouver BC, no active ventures) spend 2–3 months building a co-founder connection product whose wedge is SERIOUSNESS FILTERING (a pool of founders verified-active by behavior — activity decay / paid membership / re-commitment / application+cohort), given YC CFM is free/huge but ghost-polluted, CoffeeSpace has anti-ghosting reminders yet still has "inactive" complaints, and Bumble/The League prove liveness/exclusivity mechanics elsewhere? Kill-or-commit.

---

## Advisor Responses

### The Contrarian (anonymized as B)
The wedge assumes "seriousness" is the binding constraint on match speed. It isn't. Co-founder matching is a thin two-sided market with a search problem: even two fully-committed founders need aligned domain, stage, skills, equity expectations, chemistry. Strip the ghosts and median-time-to-match barely moves — the bottleneck was compatibility density in a tiny pool, not liveness. Worse: mechanisms (decay, check-ins, response-time gates, paid membership) all EJECT users. YC wins precisely because it's free and huge. CoffeeSpace already has anti-ghosting reminders and STILL gets "inactive" complaints — that's your future review, verbatim, because the serious founder who SUCCEEDS also goes inactive; you can't distinguish "ghost" from "succeeded and left." Your filter punishes success. Cold-start is fatal for a solo founder: day one you have zero verified-active founders, nothing to filter. YC can hard-gate tomorrow with one flag if it worked — they don't; that's evidence, not opportunity. Paid membership selects for people with money to burn, not the ramen-eating committed builder. **Kill it.** If you must proceed: skip the 2–3 month build, manually run one Vancouver in-person cohort of 20 by hand, prove people pay before writing a line of decay logic.

### The First Principles Thinker (anonymized as D)
The wedge isn't "seriousness filtering" — that's a mechanism you've fallen in love with. What a searching founder wants is ONE good co-founder, fast — not a cleaner pool. Filtering ghosts is a proxy, and proxies are where products die. The real question: is time-to-match dominated by pool quality or by search/coordination? YC's 100-day median with a VETTED pool suggests coordination and fit are the bottleneck, not liveness. Remove every ghost tomorrow and if the median stays 80 days, the entire thesis collapses. Second buried assumption: "serious" is not a stable verifiable property — it's contextual and fluctuating; a founder is half-in until the right person makes them all-in. Your decay mechanic punishes people for the rational behavior of pausing a bad search — you'd filter out someone perfect for match #3 who went quiet after two duds. Reframe: you're not building a filter, you're building a liveness SIGNAL — and a signal is a feature, not a company. The question to answer before a line of code: can you get 20 genuinely-searching Vancouver founders in a room this month, free, with a spreadsheet? If you can't create liveness at N=20 by hand, no algorithm creates it at N=2000. **Kill the build. Run the spreadsheet test first.**

### The Expansionist (anonymized as A)
Kill the framing that this is a "co-founder matching product." The wedge — behavioral verification of live intent — is bigger than cofounders. You're building a proof-of-liveness layer for high-stakes two-sided search; cofounders are the beachhead where pain is sharpest and the incumbent (YC CFM) deliberately won't solve it because free+huge is their model, not yours. The same activity-decay + skin-in-the-game engine resells into every ghost-poisoned market — early hiring, angel/founder intros, agency-client, freelance. Prove the mechanic in cofounders, then the filtering IP and the "everyone here is actually here right now" brand travels. Bigger upside inside cofounders itself: a curated, verified, currently-active pool is exactly what a16z scouts, angel groups, and accelerators would pay to ACCESS — a data/deal-flow business hiding under a matching app. The Vancouver in-person layer isn't a nice-to-have — local density + real events is the one thing YC's global pool structurally cannot replicate, seeding testimonials and network effects a remote-only app can't buy. **Verdict: Commit — but build the liveness engine, not the dating app.** Floor is a niche tool; ceiling is trust infrastructure for serious matching everywhere.

### The Outsider (anonymized as E)
The word "serious" is doing a lot of work, and I don't trust it. Every ghost on YC CFM thinks THEY'RE serious — it's the others who are half-in. So who opts into a "for serious people only" pool? Everyone. The label filters nobody. Naive question the pitch skips: how does the founder actually KNOW the waiting is the other side not being there, versus just not being interested in YOU? Someone can be logged in daily, "actively searching," and still ignore your message because you're not a fit. Activity is not interest. You'd hide inactive ghosts and still get silence from active ones — the exact CoffeeSpace complaint. That's a warning, not a gap. The mechanic that makes the pool good is the same one that empties it: kick out inactive-72h + paywall + weekly re-commitment aggressively shrinks an already-tiny pool; day one it's literally empty. A dating app with ten serious people is worse than a messy one with ten thousand. And why pay to join your empty app when YC CFM is free and already shows last-active — the exact signal you're selling? **Verify DEMAND first:** find 20 serious searchers, ask if they'd pay. If they hesitate, they're your ghosts too.

### The Executor (anonymized as C)
**Monday morning: skip the build entirely.** You run a concierge Airtable + Typeform + Stripe payment link. The "activity verification" is YOU, manually DMing every member every 72h. If that manual loop doesn't produce paying users, no decay algorithm will. The manual MVP: Typeform application (5 questions, hard filter on "are you searching THIS WEEK"), approved founders pay BEFORE entry, you hand-match by DM. You are the decay algorithm — anyone who ghosts a check-in gets removed and you tell the pool "we removed 3 inactive members this week." That story IS the product. **Named Vancouver channels for the first 25:** Vancouver Startup Week Slack, Launch Academy + Spring Activator alumni lists, VanFUNDING / Vantec, r/vancouver + r/startups threads, League of Innovators, BCIT/UBC/SFU entrepreneurship Slacks, New Ventures BC events, Hive Vancouver coworking — and DM Vancouver-listed founders directly off YC CFM. **Monetization: paid IS the filter. Price at $49/month** — free filters nothing; $49 stings just enough to repel the half-in without needing a cohort; skip $200+ (kills top-of-funnel at 25 people). **The ONE assumption:** will a serious founder pay to skip ghosts? Landing page + Stripe link this week. **Pass threshold: 10 founders pay $49 within 14 days = $490 collected.** Not 10 interested — ten charges that clear.

---

## Peer Reviews (anonymization: A=Expansionist, B=Contrarian, C=Executor, D=First Principles, E=Outsider)

**Reviewer 1:** Strongest **C** — only one converting critique into a runnable Monday test with named channels, price, falsifiable threshold. Biggest blind spot **A** — seductive but skips the cold-start wall; scales a mechanic with zero paying users. All missed: the founder's own opportunity cost (2–3 months priced against what else he'd build), and retention — this is a product users LEAVE the moment it works; churn-on-success with no repeat purchase is structurally hard to monetize past first payment.

**Reviewer 2:** Strongest **C** — executable this week, "paid IS the filter" collapses mechanism and demand test into one action. Biggest blind spot **A** — TAM fantasy justifying a solo 2–3 month build; never asks if anyone pays. All missed: liveness is a recurring SUPPLY problem needing continuous sourcing labor; even the concierge model breaks at month three; nobody costed the ongoing operator burden vs. contract-building for revenue.

**Reviewer 3:** Strongest **C** — turns critique into an executable test; sharpest insight that paid = filter. Biggest blind spot **A** — ceiling-talk over an unbuilt floor. All missed: none priced the founder's real alternative against a free incumbent; $490 proves willingness-to-pay but not a business — is "serious co-founder search" repeat-purchase or a one-time event that churns 100% on success?

**Reviewer 4 (dissent):** Strongest **D** — names the crux (pool quality vs. coordination/fit) and makes YC's 100-day vetted-pool median direct evidence against the thesis; sharpest falsifiable test. Biggest blind spot **A** — only "commit," piles TAM on an N=0 mechanic. All missed: the SUPPLY-side quality asymmetry — searchers with a live idea/traction (scarce, desirable) vs. skill-for-hire joiners (abundant). A pool "verified active" is worthless if it's all the latter; the real filter is quality/complementarity, not liveness.

**Reviewer 5:** Strongest **C** — executable, paid=filter dissolves the seriousness problem. Biggest blind spot **A** — grand TAM on an untested wedge. All missed: single-city LIQUIDITY geography — a one-city pool may be too thin to ever match regardless of ghost-filtering, making the in-person "moat" a liquidity trap; and "2–3 months of your own building" is itself the seriousness test being sold.

---

## Chairman Synthesis

### Where the Council Agrees (high-confidence)
1. **Do NOT do the 2–3 month build now.** Four of five explicitly say kill/skip the build; the fifth (Expansionist) wants to commit to a *bigger* vision but its own reviewers flagged it as ignoring cold-start. Unanimous on the near-term action: no code yet.
2. **Cold-start is the real killer, and the wedge fights it.** Every ejection mechanism (decay, paywall, re-commitment) shrinks an already-thin pool. Day one it's empty. A small strict pool is worse than a messy liquid one.
3. **Run it manually first — you ARE the algorithm.** Concierge model (Typeform + Airtable + Stripe + manual 72h DMs) tests the entire thesis with zero engineering.
4. **The test must end in money collected, not verbal interest.** Paid entry doubles as the seriousness filter AND the demand proof.

### Where the Council Clashes
- **Is the wedge a feature or a company?** First Principles + Contrarian: liveness is a *signal/feature*, not a company; the bottleneck is compatibility/fit, not liveness. Expansionist: it's *trust infrastructure* far bigger than cofounders. The reviewers broke this tie decisively against the Expansionist — grand TAM over an unvalidated N=0 mechanic. The bigger vision only earns attention *after* someone pays.
- **Strongest playbook vs. sharpest diagnosis:** Four reviewers rank the Executor's runnable test as strongest; one prefers First Principles' crux ("if median stays 80 days, thesis collapses"). These aren't in conflict — First Principles tells you *what* to prove, Executor tells you *how* to prove it. Merge them.

### Blind Spots the Council Caught (only surfaced in peer review)
1. **Churn-on-success / retention.** The product's success state is the user *leaving*. No repeat purchase, and you can't distinguish "ghost" from "succeeded and left." A monthly sub on a one-time-outcome event is structurally leaky.
2. **Supply-side quality asymmetry.** "Verified active" is worthless if the pool is all skill-for-hire joiners and no idea/traction-havers. The scarce, desirable side is quality, not liveness.
3. **Single-city liquidity trap.** The Vancouver in-person "moat" may be too thin to ever produce matches — the moat could be a trap.
4. **Founder opportunity cost.** Nobody priced 2–3 months of a full-stack founder's time against a free incumbent and other things he could build.

### The Recommendation
**Provisional KILL on the product as framed — but a cheap, time-boxed test earns a possible reprieve.** The wedge (seriousness filtering) is real as an *annoyance* but unproven as the *binding constraint*, and every proposed mechanism makes the fatal cold-start/liquidity problem worse. This is very likely a feature, not a company — and one YC could ship in a quarter.

Do NOT write decay logic, build an app, or answer the "which mechanism" question. Instead run the Executor's concierge test, instrumented by First Principles' crux. Charge money at the door. If founders won't pay to enter a hand-run pool, the wedge is dead and you saved a quarter. If they pay AND you can keep the pool liquid by hand, you've earned the right to reconsider — but as a lean concierge service, not a 2–3 month software build.

### The One Thing to Do First
Put up a one-page landing site this week — "A co-founder pool where everyone is actually searching right now. Vetted, active-verified, application-only. $49 to join." — with a live Stripe link, and drive the named Vancouver channels + YC-CFM DMs to it. **Collect real charges, not emails.**

**Green-light threshold: 10 founders pay $49 within 14 days ($490 cleared, refundable if you don't launch). Fewer than that = kill.**

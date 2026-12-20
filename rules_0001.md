# After You Get the Position — Step-by-Step Playbook
### PhD in Metacognitive AI · Rational Intelligence Lab · CISPA Saarbrücken
**Supervisor: Prof. Krikamol Muandet · Start date: no later than 1 May 2027**

This is your concrete plan from offer letter to the end of Year 1 — what to do, in what order, and **the exact language to use** at each step. Keep this file; check items off as you go.

---

## Timeline at a glance

| When | What |
|---|---|
| Offer received (target: Jan–Mar 2027) | Accept in writing within 5 days; start visa immediately |
| Weeks 1–6 after offer | Visa, contract, insurance, housing |
| 2–4 weeks before start | Read the 4 core RI Lab papers; email the postdoc; set up your machine |
| First week at CISPA | Accounts, HR, lab intro, first meeting with Muandet |
| Days 1–30 | Turn your research statement into a 1-page agreed plan |
| Days 30–60 | Stage 1 benchmark spec locked; baseline runs on 2–3 models |
| Days 60–90 | First internal results talk; first honest negative result written up |
| Months 4–12 | Stage 2–3 work; first workshop paper; conference decision |
| Year 2–3 | Harness paper, theory joint papers with postdoc, thesis |

---

## Phase 0 — The offer (do this the same week)

### Step 0.1 — Accept in writing, fast

Send within 5 days of the offer. Example email:

> **Subject:** Re: PhD offer – Metacognitive AI – Sidharth SS
>
> Dear Professor Muandet,
>
> Thank you very much for the offer. I am happy to accept the PhD position in Metacognitive AI, starting at the earliest mutually convenient date and no later than 1 May 2027.
>
> Please let me know what documents you need from me for the contract and visa, and whom I should contact for HR matters.
>
> Kind regards,
> Sidharth SS

**Rule:** never let an offer sit for a week without a reply. Silence reads as disinterest.

### Step 0.2 — Ask for what you need for the visa (same email or the next one)

German employment-based PhD = a **work/residence permit**, not a student visa. CISPA HR deals with this every year — ask them directly:

> Dear [HR contact], I am an Indian citizen and will need a German residence permit for employment as a doctoral researcher. Could you please send me: (1) the signed contract, (2) a job description letter for the embassy, and (3) any checklist you provide to new international researchers? I will book my visa appointment as soon as I have these.

Practical notes for India → Germany:
- Book the German missions India appointment **immediately** (slots are the bottleneck;4–8 weeks lead time is normal).
- Typical route for a paid PhD: residence permit for qualified employment / EU Blue Card — HR will tell you which one applies; bring contract, degrees, transcripts, proof of health insurance, passport.
- Start **health insurance** (public TK/AOK) from your first day — it is mandatory and HR will explain the German system.
- After arrival: **Anmeldung** (city registration) within 2 weeks → tax ID → bank account. HR/CISPA will give you the checklist; do not skip Anmeldung, everything downstream needs it.

### Step 0.3 — Housing

Saarbrücken is small and tight on housing. Start in week 1, not month 2:
- CISPA housing board / local groups, WG-Gesucht, Facebook groups "Wohnen Saarbrücken".
- For the first 4–6 weeks: a furnished sublet or temporary apartment is fine — do not sign a 12-month lease sight-unseen; arrive, view, then commit.

---

## Phase 1 — Before your start date (use the waiting time)

### Step 1.1 — Read these four papers properly (not skimmed)

You cited all four in your statement. You will be asked about them in week 1.

1. *Verbalizing LLM's Higher-order Uncertainty via Imprecise Probabilities* (UAI 2026) — **your Stage 4 protocol lives here.** Re-read the prompts and coherence checks; be able to explain ProbInt and MMI in 2 minutes.
2. *Truthful Elicitation of Imprecise Forecasts* (UAI 2025) — understand the impossibility result and the two-way communication fix.
3. *Integral Imprecise Probability Metrics* (NeurIPS 2025) — understand what MMI measures and when to use it instead of entropy.
4. *Fixed Points and Envelope Dynamics on Credal Hyperspaces* (arXiv 2510.04769) — skim-level is fine for you now; the postdoc will go deep. Know the question it answers: *when does a set of beliefs stop moving under repeated updates?*

Also read (10 minutes each): the Nelson–Narens metacognition framing (monitoring vs control), and one recent metacognitive-harness paper (e.g. arXiv 2605.14186) so you can discuss the external literature.

### Step 1.2 — Email the postdoc before you arrive

The postdoc is your day-to-day theory partner. First email should be short and give something:

> Dear [Postdoc name], I am joining the group in May as the doctoral researcher on the metacognitive harness. I read your work on [specific paper] while preparing my application — the interval-elicitation protocol in Section 3 is exactly what I want to build the harness around. If you have time before I start, I would love to hear what parts of the theory you think are hardest to connect to real foundation models. I will bring a first draft of the benchmark spec when I arrive.
>
> Best, Sidharth

### Step 1.3 — Recompile your three documents and pack them

Final PDFs: `CV_Sidharth.pdf`, `Cover_Letter.pdf` (salutation: *Dear Professor Muandet*), `Research_Statement.pdf`. Keep the `.tex` sources — you will reuse paragraphs for the first-year plan and the first paper's introduction.

### Step 1.4 — Environment ready before day 1

- Laptop that can SSH into CISPA cluster; PyTorch + CUDA working; a small repro of your cyclic-ring attention repo running (you will demo it in week 2).
- Make a private `phd/` folder with: this playbook, your statement, the 4 papers + notes, a running `journal.md` (date, what I did, what failed, what I learned — start it day 1, never skip more than 3 days).

---

## Phase 2 — First week at CISPA

**Order of operations:**

1. **HR day:** contract, insurance, IT accounts (email, cluster, GitLab/GitHub org), building access.
2. **First meeting with Muandet (prepare a single page — see template below).** Goals of this meeting: (a) confirm scope, (b) agree the 30-day plan, (c) ask the two questions you should never be shy about: *"Who is the external partner on this collaborative project?"* and *"How often would you like updates — weekly email or biweekly meeting?"*
3. **Lab intro:** attend the next **RISS talk** (Rational Intelligence Seminar Series) and the reading group. Say who you are in one sentence: *"I'm Sidharth, joining on the metacognitive harness — I work on whether models actually complete the computation before they answer."*
4. **Demo your work:** offer a 15-minute lab talk in week 2–3 on your attention paper (arXiv 2611.38680). This is the fastest way to establish technical credibility in a new group.

### Meeting one-pager (bring printed)

```
Sidharth SS — first meeting (30 min)
1. Goal: metacognitive harness; check computation completion, not just confidence.
2. Scope I understood from the call: PhD = empirical half; postdoc = theory half.
3. 30-day plan: lock benchmark spec (Stage 1), pick 2-3 models, run baselines.
4. Deliverables I propose for year 1: benchmark + first workshop paper + internal report.
5. Questions: project partner? update cadence? GPU budget? expected venue targets?
```

---

## Phase 3 — Days 1–30: turn the statement into an agreed plan

Your research statement is a *pitch*. Now convert it into a *contract for work* — one page, signed off by Muandet. Use this template:

```
YEAR-1 PLAN (agreed with Prof. Muandet, date: ____)
Hypothesis: hallucination = computation incompletion, not only missing knowledge.

Month 1  Stage 1: benchmark spec — task list, perturbations, double-gate for multi-hop,
         2 models (1 open-weight with probes, 1 API-only), metrics: AUROC/ECE/risk-coverage.
Month 2  Baselines: verbalized confidence, P(True), sampling consistency, semantic entropy,
         token logprobs (where available), linear probe (open model).
Month 3  First internal report: channel × model reliability map. Honest negative results included.
Month 4–6 Stage 2: causal tracing/activation patching on 2 failure types (retrieval vs composition).
Month 7–9 Stage 3: completion-signal prototype; combine with intervals (Stage 4 start).
Month 10–12 Harness v0 at black-box level; workshop paper draft (UAI/AISTATS/NeurIPS-W).

Cadence: 30-min 1-1 with Muandet biweekly; 1 page update email every Monday.
```

**Language for the follow-up email after the meeting:**

> Dear Professor Muandet, as discussed, here is the one-page year-1 plan attached. I have kept the five stages from my research statement but fixed the order and the first deliverable (benchmark + baseline reliability map by month 3). Please mark any changes you want; I will treat this as our working agreement.
>
> Best, Sidharth

---

## Phase 4 — Days 30–90: get to first results fast

1. **Lock the benchmark spec** (Stage 1) — write it as a short doc in the repo: tasks, perturbation types (paraphrase / evidence change / counterfactual / false premise), double-gate rule for multi-hop, metrics. Get Muandet's OK before coding everything.
2. **Run baselines on 2 models first** (e.g. one open 7–8B you can probe, one frontier API model). Do not wait for the perfect harness — the channel-reliability map is the first deliverable that proves the project's premise.
3. **GPU:** ask in week 1 what CISPA provides (cluster allocation vs cloud budget). Example ask:
   > For the baseline sweep I need roughly X GPU-hours on an 8B model for probing experiments (activation extraction + linear probes). Is there a group allocation I should request, or should I send a short budget estimate to you first?
4. **Write the first honest report by day 90** — in the lab's own style: state regime, seeds, and limits. Their papers literally say *"these measurements do not establish a general advantage"* — adopt that honesty from day 1; it is how this group thinks.

---

## Phase 5 — The language you should use (this is the important part)

### 5.1 — Weekly update email (send every Monday, even when the week failed)

Subject: `Week N update – Sidharth – metacognitive harness`

Template (fill the brackets, keep it to 10 lines):

> Dear Professor Muandet,
>
> Short update for week [N]:
> - **Done:** [1–2 bullets, concrete: e.g. "benchmark spec v1 committed; baselines running on Model A"]
> - **Not done / failed:** [honest bullet — e.g. "probe AUROC on GSM8K came out at 0.58, near chance; I am checking whether the probe layer is wrong or the signal is genuinely absent"]
> - **Next week:** [1–2 bullets]
> - **Blocked / need input:** [one line, or "none"]
>
> Numbers and plots are in [repo link / attached].
>
> Best regards, Sidharth

**Why this format:** this lab values descriptive honesty over spin (read their limitations sections). A failed experiment reported clearly earns you more trust than a vague success.

### 5.2 — When you are stuck (never stay silent for more than 5 days)

> Dear Professor Muandet, I have been stuck on [specific thing] for [N] days. What I tried: (1) …, (2) …, (3) …. My best guess now is [X] vs [Y]. Could we spend 10 minutes on this in our next meeting, or should I explore [option] first?
>
> Best, Sidharth

Three parts always: what you tried, your current hypothesis, and a specific ask. Never write only "I am stuck."

### 5.3 — When you disagree with feedback (push back respectfully)

> Thank you — I see the point about [his concern]. One hesitation: if we [his suggestion], we lose [specific thing, e.g. the causal identification in Stage 2]. Could we try [his idea] on [small subset] first and compare with my original plan on the same data? I am happy to go with whichever works better.

### 5.4 — When an experiment fails (report it, don't hide it)

> This week's result did not come out as hoped: [what you measured] came in at [number] against [expected]. Two possible reasons: [A] and [B]. I think [A] is more likely because [evidence]. Next I will run [cheap check] to separate them. Even if the signal stays weak, that is a publishable negative result for the benchmark paper, and I will write it up properly.

### 5.5 — When you need something (money, time, resources)

Conference / travel (they have an annual budget — ask once a year, early):

> Dear Professor Muandet, I would like to attend [conference] in [month] to present [paper/workshop draft]. Registration + travel estimate is about €[X]. Is this within the group budget for this year, and should I book now or wait until the paper is accepted?

Deadline extension / scope question:

> I want to check before I over-commit: for [milestone], is a solid internal report enough for now, or do you want a full paper draft by [date]? I can do both only if we move [other thing] to next quarter.

### 5.6 — Talking to the postdoc (your theory translator)

> Hi [name], I am implementing the interval decision rule from your side of the project — I have a question about [specific point]. My current reading is [X]; if that's wrong, a 15-minute call this week would save me a few days. Also, if you have a toy example where the credal set should shrink but doesn't, that would be a great test case for my harness.

### 5.7 — Saying no to scope creep (it will happen)

> That is an interesting direction. Right now my agreed year-1 deliverable is [X], and adding [new thing] would delay it by roughly [N] weeks. Can we park it in a "later" list and revisit after [milestone]? I do not want to start three things and finish none.

### 5.8 — Short phrases that work well in this lab's culture

| Situation | Say this |
|---|---|
| Reporting a result | "Under [regime/seeds], we measure [X]. This does not establish [stronger claim] yet." |
| Asking a question | "My current understanding is [X]. Where does it break?" |
| Giving credit | "This builds directly on [person's/paper's] idea; my addition is [Y]." |
| Receiving praise | "Thank you. The part that still worries me is [honest weak point]." |
| Ending any email | "Happy to discuss in person if easier." |

---

## Phase 6 — First-year milestones (put these dates in your calendar)

| Month | Deliverable |
|---|---|
| 1 | Year-1 plan agreed (one page, countersigned) |
| 2 | Benchmark spec frozen; baseline pipeline running |
| 3 | **Channel × model reliability map v1** (first internal report) |
| 4–6 | Causal tracing on 2 failure modes; first "where does it break" figure |
| 6 | Lab talk #2: results so far (be the person who shows numbers, good or bad) |
| 7–9 | Completion-signal prototype; interval + certificate decision rule working |
| 9 | Decide target venue for the first paper (my suggestion: UAI or AISTATS — they fit this community and this lab publishes there) |
| 10–12 | Harness v0 + workshop/conference paper draft; year-2 plan with Muandet |

**Standing rule:** every quarter, re-read your research statement and mark which stage you are in. If you drifted, say so in the Monday update — drift hidden for 6 months is the classic PhD failure, and this lab's style (honest scoping) makes it safe to admit early.

---

## Phase 7 — Things to never do

1. **Never overclaim.** The lab's own papers say "descriptive, not a general advantage." Match that. One measured number > three adjectives.
2. **Never compare your work to theirs in a condescending way** — you already know the balance: credit the output-level work, add the mechanism-level work.
3. **Never go silent for two weeks.** Monday updates are the cheapest trust you will ever build.
4. **Never start an experiment you cannot describe in one sentence** to your supervisor.
5. **Never let the visa/housing admin eat research time** — do it in Phase 0/1, not in month 2.
6. **Never forget the postdoc is on your side.** Theory questions go to them first; Muandet for direction and decisions.

---

## Quick reference — who to go to for what

| Need | Person |
|---|---|
| Direction, scope, money, conference, grades of progress | Prof. Krikamol Muandet |
| Imprecise probability math, credal sets, decision rules, MMI | The postdoc (theory half) |
| Contract, visa letters, insurance, cluster accounts | CISPA HR / IT |
| Benchmark ideas, coding, experiments | You — and the group's shared repos |
| Anything unclear in this playbook | Re-read Phase 5, then ask |

---

*Start date ≤ 1 May 2027. The clock starts when you accept the offer, not when you land in Saarbrücken.*

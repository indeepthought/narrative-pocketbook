# Narrative & Communication Pocketbook

**Start from the situation you are in, not the framework.**

A single-file, offline-capable reference that takes you from *the situation on your desk* to *the framework that actually fits it* — with the sentence you could say out loud already drafted.

👉 **[Open the pocketbook](https://indeepthought.github.io/narrative-pocketbook/)**

Companion to the **[HR Diagnostic Pocketbook](https://indeepthought.github.io/hr-pocketbook/)**, which starts from the symptom instead.

---

## The premise

Communication advice is unusually prone to confident assertion with nothing behind it. It is also organised backwards — by framework, so that you have to already know the answer in order to look it up.

Problems do not arrive as frameworks. They arrive as situations:

> *I have to announce a decision people will not like.*
> *I need a budget approved by people above me.*
> *We communicated it and nothing changed.*
> *There's a rumour and the story is being written without me.*

So this is organised by the situation. You find the one you are in, and it gives you a triage question first — the one that usually reveals which of three different problems you actually have. Only then does it offer frameworks, best fit first.

The "it didn't land" example makes the point. Three failures wear the same face and the fixes have nothing in common: the message never **reached** them, it reached them and never **registered**, or it registered perfectly and failed to **persuade**. Resending it louder addresses only the first, and even then badly.

## What's in it

**8 situations**, each with a triage question, 3 frameworks ranked by fit, and 5 adjacent frameworks for when the fit is wrong.

| The situation | Ask this first | Best fit |
|---|---|---|
| I have to announce a decision people will not like | Are you defending the outcome, or the way you reached it? | The four justice dimensions |
| I need a decision, budget or approval from above | Am I asking for a decision, or reporting a problem? | Pyramid Principle & SCQA |
| I need a strategy narrative people can repeat | Can one person two levels down say it back? | Sensegiving (Gioia & Chittipeddi) |
| We communicated it. Nothing changed | Reach, registration, or persuasion? | Elaboration Likelihood Model |
| I need to move people who don't report to me | What do they need that I have? | Cohen & Bradford currencies |
| There's a vacuum and the story is being written without me | Rumour, leak, or crisis? | Situational Crisis Communication Theory |
| I have to say something hard to one person | A decision, or a conversation? | The three conversations |
| I have the analysis. I need it to land | What decision should this number change? | Graphical perception |

**24 framework cards.** Each gives you the claim in one line, the single question the framework forces you to ask, a numbered run-through, a worked example, **sample language you could actually say**, what to do, what to avoid, where the framework will *not* work, an expandable full brief, and a link to read further.

**40 adjacent frameworks**, each with a note on when to reach for it instead.

## The evidence badges

Every framework carries an honest rating:

| Badge | Meaning |
|---|---|
| **Well evidenced** | Replicated, peer-reviewed support. Defensible in front of a board. |
| **Mixed / contested** | Useful, but disputed, thinly sampled, or narrower than its popularity suggests. |
| **Practitioner heuristic** | Logic, not data. Often genuinely useful — but do not present it as a finding. |

This field has a wider gap between popularity and evidence than almost any other. Several standards come out badly:

- **Kübler-Ross "change curve"** — no empirical support as a model of organisational change response, and derived from conversations with dying patients. [McGill's Office for Science and Society on why the stages should be retired](https://www.mcgill.ca/oss/article/health-history/its-time-let-five-stages-grief-die).
- **Sinek's Golden Circle** — no peer-reviewed support I am aware of, and the neuroscience claims attached to it are not credible.
- **The hero's journey** — a contested thesis in comparative mythology, repurposed as a business template.
- **Duarte's Sparkline** — a genuinely useful structure, derived by analysing speeches already judged great. The sample is selected on the outcome, so the shape cannot be claimed to cause the effect.
- **Nonviolent Communication** — small studies, self-reported outcomes, and no scholarly evidence in the original book.
- **Allport & Postman's rumour formula (R ≈ i × a)** — presented in management texts as a law; it is contested, and the better-supported account replaces importance and ambiguity with uncertainty and anxiety.
- **Cialdini's principles** — better supported than most of this genre, thanks to a field-research base. But the popular literature around it is thick with unsourced percentages. Use the principles; don't quote the statistics.

And two findings worth carrying into a meeting, because they contradict standard practice:

- **Feedback is not reliably helpful.** [Kluger & DeNisi's 1996 meta-analysis](https://mrbartonmaths.com/resourcesnew/8.%20Research/Marking%20and%20Feedback/The%20effects%20of%20feedback%20interventions.pdf) — 607 effect sizes, 23,663 observations — found feedback improved performance on average (d = .41) but that **over 38% of effects were negative**. Feedback that directs attention to the self rather than the task is the proposed mechanism for the harm. This has been available since 1996 and has had almost no effect on how organisations design performance management.
- **"Natural frequencies" means something specific.** [Gigerenzer, *BMJ* 2011](https://pure.mpg.de/rest/items/item_2099208_9/component/file_3562683/content): the reasoning advantage applies to *joint* frequencies (a population broken into non-normalised counts), **not** to simple frequencies like "20 in every 1,000" — which one randomised trial found no better than percentages. Plain counts are still clearer than percentages for most readers; just don't claim the research says more than it does.

## On the links

Every URL was surfaced through a live web search rather than recalled from memory, and the ones most exposed to link rot were opened and confirmed to load. Where no reliable free source existed, the card gives a precise book or paper citation instead of a link — **no URL has been invented to fill the field.** Six frameworks are cited without links for exactly this reason.

Only two numbers appear anywhere in the book, and both are quoted from papers that were opened and checked. Everywhere else the evidence notes describe direction and confidence without a figure. That is deliberate.

## Using it

Open the page. Type a plain word into the search box — `restructure`, `approval`, `narrative`, `rumour`, `feedback`, `data`, `influence` — and the matching situation surfaces. Click it.

You get the triage question first, then the frameworks with the best fit flagged. Click **Full brief** on any card for the deeper read.

It is a single HTML file with no dependencies, no build step, no tracking and no network calls. Save it locally and it works on a plane.

**Print it** and every full brief expands automatically, giving you a paper reference.

## A note on the sample language

The wording in each card is a starting draft written to illustrate the framework, not vetted copy. Anything touching separations, pay, patient safety or regulated disclosure should go past legal — and past your own reading of the audience — before it goes out.

## Who it's for

HR business partners, people leaders, communications teams, and anyone in a staff function whose influence depends on being believed. It assumes you can handle a real framework and a real caveat, and does not simplify to the point of uselessness.

## Extending it

Adding a situation or a framework card means editing one JavaScript array in `index.html`. See **[CONTRIBUTING.md](CONTRIBUTING.md)**.

Three known gaps, if you are looking for somewhere to start:

1. **No situation for external and media communication** — a genuinely different discipline with its own frameworks, and it deserves its own tile rather than being folded into the crisis one.
2. **Nothing on multilingual and cross-cultural delivery.** For a group operating across several Indian states and languages, the assumption that one narrative travels intact is doing unexamined work throughout this book.
3. **Nothing on written asynchronous communication** — the medium most organisational communication actually uses, and the one least served by frameworks built for speeches and meetings.

## A caveat on attribution

Framework origins, authors and dates are drawn from a mix of live source checks and general knowledge. Where a specific figure or finding matters to a decision you are about to take, go to the primary source. The evidence notes tell you which claims I was confident about and which I was not — that distinction is the point of them.

## Licence

[CC BY 4.0](LICENSE). Use it, adapt it, share it — attribution appreciated.

---

*Companion volume: [HR Diagnostic Pocketbook](https://indeepthought.github.io/hr-pocketbook/) — start from the symptom, not the framework.*

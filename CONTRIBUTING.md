# Contributing

The pocketbook is one HTML file. All the content lives in a single JavaScript array called `DATA` near the bottom of `index.html`. You do not need to touch the CSS or the rendering code.

## The three rules

**1. Start from the situation, not the framework.**

A new entry earns its place because someone is actually in that situation, not because a good framework exists and needs a home. If you cannot write the situation as a first-person sentence a real person would say — *"I have to announce a decision people will not like"* — it does not belong here yet.

**2. Rate the evidence honestly.**

If a framework is popular and weakly supported, say so. The badges are the reason this document is worth more than a listicle, and one flattering entry undermines every other one. Three values:

| Value | Use when |
|---|---|
| `"strong"` | Replicated, peer-reviewed support. Defensible under scrutiny. |
| `"mixed"` | Disputed, narrowly sampled, or thinner than its popularity implies. |
| `"heur"` | Logic and practitioner experience, not data. |

If you are unsure, use `"mixed"` and say what you are unsure about in `evNote`. **Never invent a citation, a statistic, a URL or a study.** "I could not verify this" is a legitimate and useful thing to write in a card.

**3. Every link must be real, and checked.**

Do not write a URL from memory. Search for it, open it, confirm it loads and says what you claim it says. If no reliable free source exists, use `src:{label:"..."}` with **no `url` key** — the page will render it as a citation and say plainly that no link is given. A dead or wrong link costs more credibility than a missing one.

The same discipline applies to numbers. If you want to put a percentage in a card, open the paper and read the figure. If you cannot, write the direction of the finding without the number.

---

## Adding a framework to an existing situation

Find the situation in `DATA` and add an object to its `models` array. **Order matters** — the first framework in the array is rendered as "best fit for this situation".

```js
{
  name:"Framework name",
  origin:"Author, <em>Publication</em> (year)",
  ev:"strong",                  // "strong" | "mixed" | "heur"
  evNote:"What the evidence actually supports, and what it does not. Flag \
          anything you could not verify. This field is the point of the project.",
  claim:"What the framework asserts, in one sentence.",
  q:"The single question the framework forces you to ask.",
  run:[
    "Step 1 — concrete and doable.",
    "Step 2 — someone with 20 minutes should be able to follow this.",
    "Step 3 — say what to look at, not just what to think about."
  ],
  ex:"<b>Worked example.</b> A specific situation, what the naive approach was, \
      what changed when the framework was applied, and what the outcome was.",
  lang:"<p>&ldquo;Words someone could actually say out loud.</p>\
        <p>Two or three short paragraphs, in the register a real person uses.&rdquo;</p>",
  bp:[ "Three do-this practices.", "Specific.", "Each one earning its line." ],
  av:[ "Three avoid-this practices.", "The failure, and why it fails.", "Not generic warnings." ],
  nogo:"The situations where this framework will not yield a useful result — not \
        its minor weaknesses, but the cases where applying it makes things worse.",
  src:{label:"Full citation, with page or volume numbers", url:"https://checked-and-loads.example"},
  brief:"<p>Three to five paragraphs of depth.</p><p>Use <strong>bold</strong> for the \
         things worth remembering. Assume an intelligent reader who does not need \
         the concept simplified.</p>"
}
```

### Field notes

- **`q`** is the hardest field and the most important. It should be answerable, uncomfortable and specific. *"Do people think this happened to us, by accident, or on purpose?"* works. *"Have we considered our stakeholders?"* does not.
- **`run`** must be executable. Aim for 5–7 steps.
- **`ex`** must be a worked example with a before and an after. A description of the framework restated as a scenario is not a worked example.
- **`lang`** is the field readers use most. Write what a person would actually say, out loud, including the awkward parts. Sanitised corporate wording here defeats the purpose. Use `&ldquo;` / `&rdquo;` for quote marks so the JavaScript string stays valid.
- **`nogo`** is not optional and is not the same as a weakness. It answers: *in what situation would using this framework produce the wrong outcome?* A card without one is marketing.
- **`src`** — either `{label, url}` with a checked link, or `{label}` alone. Never a guessed URL.
- **`brief`** takes raw HTML. Keep it to `<p>`, `<strong>` and `<em>`.

## Adding an adjacent framework

Lighter weight — one line in the situation's `adjacent` array:

```js
{ n:"Framework name", w:"When to reach for this instead, and any caveat." }
```

Flag caveats inline so they are visible without opening anything, and link the critique where one exists:

```js
{ n:"Kübler-Ross change curve", w:"<span style='color:var(--amber)'>Caution:</span> \
   empirically unsupported as a model of organisational change response." }
```

## Adding a whole situation

Add an object to the top level of `DATA`:

```js
{
  id:"short-slug",
  sit:"&ldquo;The first-person sentence describing the situation.&rdquo;",
  keywords:"words people search for, including synonyms and the wrong words they might use",
  triage:"The triage question — short enough to remember.",
  triageBody:"<p>The distinction that matters, and why the obvious reading is usually \
              wrong.</p><p>Then the cheap test that separates the cases.</p>",
  models:[ /* 3 framework objects, best fit first */ ],
  adjacent:[ /* 5 adjacent objects */ ]
}
```

**`keywords` deserves care.** It drives the search box, and search only works if it matches the word someone reaches for under pressure — which is often the imprecise one. Include the wrong words. Someone facing a leak will type `rumour` or `whatsapp`, not `information asymmetry`.

**`triageBody` is the highest-value writing in the project.** Most of these situations contain two or three distinct problems that look identical and have unrelated fixes. Name the distinction, then give the cheap test. That is what stops a wrong framework being applied well.

---

## Testing your change

No build step. Open `index.html` in a browser and check:

- [ ] The tile appears, and the "best fit" line names the framework you intended
- [ ] Your keywords surface it in the search box
- [ ] The **Full brief** toggle opens and closes
- [ ] Every **Read more** link opens and loads
- [ ] Nothing is broken — a stray straight quote inside a `DATA` string silently kills the whole page

That last one catches most errors. If the page renders blank, you have a syntax error: open the browser console (F12) and it will name the line.

You can also validate the array without a browser:

```bash
node --check <(sed -n '/^const DATA/,/^\];/p' index.html)
```

And check that every card has every field:

```bash
node -e "$(sed -n '/^const DATA/,/^\];/p' index.html); DATA.forEach(d=>d.models.forEach((m,i)=>['name','origin','ev','evNote','claim','q','run','ex','lang','bp','av','nogo','brief','src'].forEach(k=>{if(!m[k])console.log('MISSING',d.id,i,k)})));console.log('checked',DATA.length,'situations')"
```

## Style

Sector-neutral in the frameworks; specific in the examples. The worked examples in this edition draw on education and healthcare because that is where they were written, but a contributed example from an insurer or a manufacturer is welcome — the framework has to work without translation, the example does not.

British spelling, for consistency with what is there.

Write for someone who is capable and short of time. Do not simplify the concept; do compress the prose.

## Pull requests

One situation or one framework per PR. In the description, say what the framework is for, why the evidence rating is what it is, and what you checked the source link against. The rating and the link check are the parts most worth discussing.

---

*Companion project: [HR Diagnostic Pocketbook](https://github.com/indeepthought/hr-pocketbook) — same structure, entered from the symptom instead of the situation.*

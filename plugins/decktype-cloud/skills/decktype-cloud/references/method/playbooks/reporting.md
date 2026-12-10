# Playbook: reporting and steering

Read [core.md](../core.md) first. This playbook adds what is specific to
decks that report on a period and steer a business or a project.

A reporting deck is not a show you pull off once. It is an **instrument the
same people reread every period**. It succeeds when, in under a minute, the
reader sees what is off-normal, knows why, and knows what is expected of
them. Beauty, variety and narrative come after, and often get in the way.

## 1. When to use, and when not

Use it for:

- monthly or weekly KPI reporting, business review (WBR, MBR, QBR);
- quarterly internal review and board pack;
- steering committee (COPIL) of a project or programme;
- project status update (one to three pages);
- post-mortem, incident review, retrospective, after-action review (RETEX);
- investor update deck sent to existing shareholders.

Do not use it for:

- a one-off recommendation that needs a yes or no (budget, go/no-go,
  restructuring): read [decision.md](decision.md). A COPIL page that asks for
  an arbitration borrows from it, but the deck stays a reporting deck;
- raising money from new investors: [investor-pitch.md](investor-pitch.md);
- results presented to clients or the public: [sales.md](sales.md) or
  [keynote.md](keynote.md).

## 2. What the audience must be able to do after it

Say where things stand against plan; name the two or three exceptions, their
cause and their impact on the landing (the forecast for the period end);
give the decisions or resources asked of them, with owner and date; and
trust the numbers, because definition, scope, cut-off and source are visible.

The reader is busy and often alone: most board directors surveyed say
finding the key message in their papers is like searching for a needle in a
haystack (Board Intelligence). Design for the reader with five minutes
before the meeting.

## 3. The family of decks

| Variant | Mode | Slides | Timing |
| --- | --- | --- | --- |
| Monthly performance review | Both: pre-read, then projected | 10 to 15 main, appendix as long as needed | 30 to 60 min |
| Weekly business review | Read together, page by page | One page per metric, same chart each time | 60 min for the whole set |
| Quarterly review, board pack | Read (sent 1 to 2 days before), the meeting is for discussion | 15 to 25 main, plus appendix and glossary | 2 to 3 h, timed agenda |
| COPIL | Presented, then sent as the record | 8 to 15 | 60 to 90 min |
| Status update | Read, often in a message | 1 to 3 | 15 to 30 min |
| Post-mortem, RETEX | Read and amended by several, then shared | 6 to 10 | 45 to 60 min review |
| Investor update deck | Read | 6 to 12 | Monthly or quarterly |

Pre-read wants dense and self-supporting, the live session stripped down.
Keep **the same visuals** in both: the read version carries more annotation,
the presented one builds the same chart step by step (Storytelling with
Data). When the deck is both, build the read version and move the spoken
commentary to speaker notes.

## 4. Arcs

### Arc A: monthly performance review (default)

Prefer it for any recurring KPI review. It combines Amazon's order (previous
actions, then the score, then metrics in causal order, reviewed by
exception), a summary at the top, and a consistent actual/plan/forecast
notation.

| # | Role | Content | Decktype |
| --- | --- | --- | --- |
| 1 | `cover` | Period, data cut-off date, version, distribution (internal, confidential) | `standard/titre` (eyebrow "Revue mensuelle · Octobre 2026", subtitle "Données arrêtées au 31/10"); not `premium/title-image`, which forces a photo |
| 2 | `summary` | 3 to 5 findings ranked, worst first; overall status; the decisions that will be asked | `premium/checklist` (title budget 95) or `premium/takeaway-list` (3 points max) |
| 3 | `table` (actions follow-up) | Last period's actions: owner, due date, status, one-line comment | `standard/tableau` (`entetes`: "Action", "Statut", "Échéance", owner inside the text) or free `table` for 4 to 5 columns |
| 4 | `table` (the score) | 8 to 15 indicators: actual, gap to plan, gap to prior year, status as word and color | Free `table` bound to the CSV, status cells styled with `fill` and `text_color` |
| 5 to 9 | `chart`, one per exception, in causal order | Chart with references (plan, prior year), cause, quantified impact, action, owner | Free slide: free `chart` on two thirds, commentary column in free text, footer line (source, period, cut-off) |
| 10 | `chart` (landing) | Forecast vs plan, bridge of the gaps by cause | Free `chart` in bars (no native waterfall: chart the gaps by cause as bars) |
| 11 | `risks` | 3 to 5 lines: likelihood, quantified impact, owner, mitigation | `standard/tableau` ("Risque", "Impact", "Parade") or `premium/matrix-2x2` (qualitative only) |
| 12 | `ask` (decisions) | Per decision: options, recommendation, cost of not deciding, deadline | `premium/checklist` or a free slide |
| 13 | `closing` | Decision and action record, next review date | `standard/cloture` |
| A | `appendix` | Every metric in the same chart format, definitions and favorable direction, scope or method changes, sources | The exception page layout, repeated |

Pages without exception go to the appendix, but they exist: the reader must
be able to check that what is not commented is normal.

### Arc B: COPIL and status update

Prefer it for a project or programme. Open on the overall status and the
decisions expected, so the committee listens knowing what it will be asked.

`cover`, `summary` (overall status with its trend, decisions expected today),
`plan` (milestones: baseline, actual, forecast; `premium/timeline` up to 5
dates, a free `table` beyond), `table` (budget: committed, spent, remaining,
landing), `risks` (five at most, each with an owner), `ask` (arbitrations:
options and recommendation, built as in [decision.md](decision.md)), `plan`
(next steps, `premium/roadmap` or `standard/tableau`), `closing` (decision
record).

A tolerance breach that is **forecast**, not yet observed, gets its own
exception page: cause, consequences, options, recommendation (PRINCE2 manages
by exception on forecast breaches). Escalate it before the next COPIL when
needed. A status update is one page: done since last time, planned until next
time, blockers, help needed, status and its trend; use a free slide or
`premium/content-two-cols` (title budget 102).

### Arc C: post-mortem and investor update

**Post-mortem, RETEX.** `summary` (two sentences: what happened, its impact,
plus the blameless frame), `key-figure` (impact: duration, users, cost;
`premium/big-number` with the unit in `label`), `table` (chronology: incident
timelines outgrow the 5 dates of `timeline`), `before-after` (what was
supposed to happen vs what happened, the first two after-action questions;
`premium/before-after`), `insight` (trigger and root causes; `premium/loop`
when the cause is a feedback mechanism), `comparison` (went well, went badly,
where we got lucky), `plan` (preventive actions: owner, date, priority;
`premium/checklist`), `closing`.

**Investor update deck.** Follow the venture board-pack school (Sequoia, Bain
Capital Ventures, Creandum): `summary` (CEO note: highlights, lowlights, where
we need help), `table` (5 to 6 key metrics vs plan and prior period), `chart`
(the core metric vs plan), `key-figure` (cash and runway), one `chart` or
`table` per exception, `ask` (specific help: introductions, hires, advice),
`appendix` (glossary of definitions). Lowlights get more space than
highlights.

A board pack adds a timed agenda (inform, discuss or decide per item), one or
two deep-dive topics and the closed session.

## 5. Must carry, and evidence expected

**Must carry:**

- the period, the cut-off date and the version on the cover, and the cut-off
  on every page with figures (pages travel separately);
- a reference for every figure: plan or budget, prior year, prior period. A
  number alone says nothing (Few: "compared to what?");
- the gap stated directly, often in percent; never make the reader subtract;
- for each exception: what (the gap, once), why (the cause and its proof), so
  what (impact on the landing or the target), what we do (action, owner,
  date);
- written status criteria (what green, amber and red mean, on a forecast);
- the decisions asked, and the record of last period's decisions.

**Evidence expected:** the data itself, bound to a CSV. Unit, period, scope
and source under every chart and table. A cause is evidence too: if the user
did not give it, write `Cause à confirmer par [propriétaire]` (or
`Cause to be confirmed by [owner]`) and list it at delivery. Never produce a
plausible cause ("seasonality", "market context"): an improvised explanation
is exactly what a review exists to prevent (Amazon forbids it). "We do not
know yet" is a legitimate answer. Missing values are `XX`.

## 6. Density by mode

| Mode | Words per slide | Pace | Notes |
| --- | --- | --- | --- |
| Read (pre-read, board pack, investor update) | Up to about 120 on an exception page (title, 40 to 70 words of commentary, footer) | 1 page per 1 to 3 min of reading | A dense but well-notated page does not overload: the eye scans and stops on what matters. Amazon printed four charts per landscape page |
| Presented (COPIL, live review) | 15 to 40, commentary moved to notes | 3 to 5 min per exception, seconds per routine page | Build the chart, then the reference, then the gap |
| Both | Read version on the slide, the live run follows the notes | As above | Same visuals in both versions |

At most three series per chart (Decktype rule); warn beyond five lines.

## 7. Titles

- **Exception pages: message titles**, a full sentence with the finding and,
  when known, its cause. Reading only these titles must tell the period.
- **Stable follow-up pages: standardized descriptive titles are correct**
  ("Taux de conversion, % des visites, octobre 2026"), because the structure
  is fixed. A message forced onto a page with nothing notable produces hollow
  sentences. This is the one use where a topic title is the right choice.
- A title never contradicts its chart, nor claims a trend the data does not
  show (a typical failure of generated text).
- Message titles run 60 to 110 characters: use a free slide or a composition
  with a long title budget (`content-text` 114, `content-two-cols` 102,
  `checklist` 95), never truncate the message.

Examples:

- "Octobre : chiffre d'affaires à 96 % du budget, marge tenue, recrutement en retard de 4 postes"
- "Le taux de conversion recule pour le 3e mois : la nouvelle page tarif est en cause"
- "Atterrissage à 98 % du budget si le canal partenaires se redresse en décembre"
- "5 actions sur 7 soldées ; la relance tarifaire glisse à décembre"
- "Q3 revenue at 94% of plan: churn, not acquisition, explains the gap"
- "Migration slips four weeks: we need a scope decision by 15 January"

## 8. Design register

- **Sober, always.** Images only as proof (a screenshot of a broken customer
  journey, a site photo in a construction COPIL); a customer verbatim is read,
  not illustrated. This overrides the taste for veiled full-bleed photos:
  decoration is noise reread every period. Sober is not poor: clean grid,
  generous margins, theme colors.
- **Repeat on purpose.** Same chart type, same colors, same scales and same
  position for the same metric, on every page and in every edition. Readers
  build a sense of normal through repetition: Amazon insists on identical
  colors, chart formats and fonts week after week so executives develop a
  fingertip feel for the numbers, and Few lists meaningless variety as a
  dashboard pitfall. **This is the exception to the method's variety rule:**
  repeat the same exception-page layout as often as needed, and treat the
  `repeated_template` lint finding as expected here, not as a defect.
- **Consistent notation, IBCS style.** Actual: solid dark fill. Prior year:
  solid light grey. Plan or budget: outline without fill. Forecast: hatched,
  or a light tint with an outline. Ratios drawn thinner than base measures
  (half-width columns, thin lines). The reader recognizes the scenario
  without a legend (a lab study found faster, more accurate analysis with
  this notation; sponsored by a firm that sells it, so indicative).
- **Gap colors by impact, not by sign**: rising costs are unfavorable, red.
- **Never color alone**: about one man in twelve has a color vision
  deficiency. Every status carries a word ("À risque", "On track"), a letter
  or a shape. Weather icons in French COPILs (`sun`, `cloud`, `cloud-rain`,
  `cloud-lightning`; check names with `deck icons list`) always come with the
  word.
- **Charts.** `standard/graphique` takes one series, so no plan or prior
  year: prefer a free `chart` (`lines` with the plan series `dash: dashed` in
  grey, or `bars`). Bars from zero, same axis maximum for the same measure
  across pages, series labelled at the line end rather than in a legend.
  Bullet graph rather than gauge; slopegraph for a two-period change across
  categories; no pie beyond five parts.
- **Tables.** `standard/tableau` (3 columns, 2 to 10 rows) or free `table`.
  Right-align numbers, same decimals in a column, negative numbers in red and
  in parentheses so they survive black-and-white printing.
- **Stage big** only the one figure that decides (landing, runway, incident
  impact) with `premium/big-number` (5 characters: "-4 %" fits, "1,8 M€" does
  not; move the unit into `label` or use a free slide). Nothing else is
  staged.
- **Numbers.** Useful precision only ("3,8 M€", not "3 848 305,93 €"); "+2 pp",
  not "+2 %", for a change of rate; French typography in a French deck.

## 9. Dynamics

Dynamics here means **a stable rhythm, not showmanship**. The rhythm is the
ritual: same day, same deck, same order, sent to every recipient, the
executive included.

- No `breath` slides, no surprise reveals. If `deck capabilities --json`
  advertises transitions, use none, or one discreet fade everywhere.
- `section` slides only in a board pack or a long review. In a COPIL, a
  navigation bar repeated at the top of every page, current section
  highlighted, tells the reader where they are in a format they know.
- In a weekly review, never skip a routine metric: a one-second glance keeps
  the sense of normal. Spend the time on exceptions.
- Build step by step only in the presented version of an exception page:
  chart, then reference, then the gap annotation.
- Bad news early, in the summary and the agenda, never saved for the end.
- **Speaker notes** carry, per exception: the full commentary, the metric
  definition ("how is this measured?" is a top question in Amazon's review),
  the owner who answers, and the answer to "why only now?".
- A strategy debate that starts on a metric is parked for a dedicated
  meeting (Amazon); note it in the record.

## 10. Closing slide

No "Merci" or "Questions ?". The closing carries:

1. the **decision and action record**: what, who, when. It becomes slide 3 of
   the next edition;
2. the **date of the next review** and what it will cover;
3. any **change in the next edition** (new indicator, new definition, scope
   change), announced to protect comparability.

In a post-mortem, the closing is the prioritized preventive actions and the
metric that will now be tracked.

## 11. Non-obvious moves

1. **Build the report as a trame and bind figures to data.** Make the first
   edition, save it as a trame with `deck recipe` (`recipes.md` of the local `decktype` skill),
   and bind every chart, table and key figure to a CSV. Each period, preview
   the refresh on last period's deck with the new CSV, inspect the
   before/after PNGs, then accept a new copy
   (`data-refresh.md` of the local `decktype` skill; one batch refreshes many
   bindings). Same format, new data, visual comparison before acceptance:
   that is the recurring reporting gesture.
2. **Never reuse last period's numbers.** A value not refreshed from this
   period's data becomes `XX` and is reported. The import date only records
   when the import was prepared: type the business cut-off date as text.
3. **Compute gaps in the CSV, not in the deck.** Aggregates sum, average,
   count, min and max; they compute no gap, ratio or growth rate. Add columns
   such as `ecart_bu` and `ecart_n1_pct` to the source.
4. **The 6-12 chart.** For a weekly metric, show the last 6 weeks and the
   last 12 months side by side on the same axis, the same metric a year
   earlier as a pale line behind, targets as markers (Amazon). Six weeks, not
   four, because stopping on a month boundary creates artifacts. Build it as
   two free `chart` elements with a shared axis maximum.
5. **To improve an existing report, add a summary page at the top** rather
   than redesigning a format the audience knows (Storytelling with Data). A
   familiar format is an asset; changing it erases the learned normal.
6. **The first edition fixes the format for a year.** Put the effort there;
   later editions change the data, not the layout.
7. **Status criteria in writing, on a forecast.** Green: on track; amber: at
   risk of missing; red: out of reach without a significant change (Amazon).
   A status that only describes the past arrives too late. Project statuses
   lean optimistic: in one study of experienced software project managers, 60%
   of reports were biased, more than twice as often toward optimism, and the
   larger the power gap, the rosier the report (Keil and colleagues). Show the
   status trend (amber last month, red now) and who corroborated it besides
   the project manager.
8. **An all-green dashboard gets checked, not celebrated.** Amazon expects to
   meet only about three quarters of its leadership goals; all green can mean
   targets set too low as much as good execution.
9. **More detail on misses than on wins**, and an explanation even when all
   is fine, otherwise the board pushes back (Bain Capital Ventures).
10. **Number every chart** top left, so people can say "chart 14", and put
    the same row of context figures under each (week over week, year over
    year, year to date vs prior year): Amazon's box scores.
11. **Annotate anomalies on the chart itself** (break, event, method change):
    the chart travels without its author.
12. **Natural limits rather than arbitrary thresholds.** To decide what is an
    exception, prefer limits computed from the series' own variation (a
    process-behaviour chart) over a flat plus or minus 10 %: a big move can be
    routine and a small one a real break. Agree the rule with the user.
13. **Post-mortem: "where we got lucky"** reveals the faults that have not
    cost anything yet (Google SRE). Then ask which tracked metric would have
    warned, and add it to the recurring review.
14. **A glossary of definitions** at the end of a board pack or investor
    update for readers outside the business (Creandum). French audiences
    readily challenge definitions and method: make that appendix solid.

## 12. Typical failures and the fix

| Failure | Fix |
| --- | --- |
| A number without comparison ("CA : 736 502 €") | Add plan and prior year, state the gap in % |
| Commentary paraphrases the chart ("Revenue up 4%") | What, why, so what, what we do |
| Invented cause ("seasonal effect") | `Cause à confirmer par [propriétaire]`, listed at delivery |
| Decorative variety: chart type, colors or layout change between pages or editions | One layout per page type, repeated; one color per metric |
| Watermelon status (green outside, red inside), no written criteria | Criteria on a forecast, status trend, corroboration |
| The decisive caveat buried in the fourth bullet level (the classic Columbia shuttle slide) | An exception page with a message title |
| Twenty metric pages of equal weight | Comment only exceptions; normal pages to the appendix |
| "Next steps" with no owner or date ("Continue commercial efforts") | Action, owner, date, or delete it |
| Smoothed tone ("slight delay" for six weeks) | Plain facts and durations |
| Blaming post-mortem (a name attached to a fault) | Impersonal subjects: "the release shipped without validation" |

## 13. Checks before delivery

Complements [rubric.md](../rubric.md).

- Every page with a figure shows period, unit, source and cut-off date.
- Every exception has a cause (or the explicit placeholder), impact, action,
  owner and date.
- No figure was carried over from last period; `deck data inspect` shows all
  bindings refreshed in the same operation, after the period end.
- Status criteria are defined on a page or in a note; no status is color
  alone.
- Same metric, same chart type, same colors and same axis maximum as the
  previous edition; any change is announced on the closing slide.
- Bars start at zero; at most three series per chart.
- Totals equal the sum of their parts within rounding; % and pp are not
  confused; French number typography in a French deck.
- Exception titles are messages; no title contradicts its chart.
- Bad news appears in the summary, not only on page 9.
- `repeated_template` findings are expected and left as is; every other lint
  finding is resolved.
- The delivery message lists every `XX` and every cause to confirm, with its
  owner.

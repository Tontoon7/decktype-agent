# Playbook: recommend and get a decision

Read [core.md](../core.md) first. This playbook adds what is specific to decks
that exist to produce an act: a vote, a signature, a "yes" written into the
minutes.

## 1. When to use, and when not

Use it for a consulting recommendation (restitution, final steering
committee), a business case or budget request, an executive committee item
(COMEX, CODIR), the decision items of a board pack, a framing note (note de
cadrage) asking for a go / no go, an internal proposal asking for budget or a
green light.

Use another playbook when nothing has to be decided ([reporting.md](reporting.md);
a board pack is reporting plus resolutions: reporting for the stable part,
this playbook per resolution), when a buyer chooses a supplier
([sales.md](sales.md)), when investors decide to invest
([investor-pitch.md](investor-pitch.md)), or when the decision is already
taken and must be announced ([keynote.md](keynote.md)).

## 2. What the audience must be able to do after it

Answer **yes or no** to one sentence, knowing what it commits now, what it
commits later under conditions, whether it can be undone, and what waiting
costs. Then name who carries the next step and which indicator will say early
if the decision was wrong.

**One deck, one decision.** When reality holds several:

1. **Nest them**: one main decision carries the others ("approve the 1,8 M€
   budget" carries three hires and a tender), as numbered sub-points of one
   resolution ("1. Approve... 2. Note that..."), three at most.
2. **Split them**: independent decisions get two decks, or one page per
   resolution in a board pack.
3. **Remove the rest.** "For information" items and side topics (other
   projects, adjacent ideas, a teaser for the next initiative) leave the deck:
   they give the room something easier to discuss than the decision.

## 3. The family of decks

| Variant | Consumed as | Body slides | Slot | Presented slides |
| --- | --- | --- | --- | --- |
| COMEX / CODIR decision | Pre-read 24 to 72 h before, projected, reread on mobile | 5 to 12 | 15 to 45 min | 2 to 5 |
| Business case | Pre-read, short pass in committee; model in a spreadsheet | 10 to 15 | 15 to 30 min | 2 to 4 |
| Consulting recommendation | Presented, then sent as the deliverable to absentees | 20 to 40 | 60 to 120 min | 8 to 15 |
| Board pack | Pre-read 2 to 4 days before, on tablet | Reporting ≤ 20 to 30 pages, one page per resolution | About 3 h | Discussion items only |
| Framing note | Read and annotated before kickoff; then the reference | 6 to 10 | 30 to 60 min | 3 to 5 |
| Internal proposal | One sponsor first, then a committee | 5 to 8 | 10 to 20 min | 2 to 3 |

Counts are common practice, not norms. Every variant ends with an appendix.

**Present at most a quarter of the slot.** Board practitioners ask that at
least 75 % of a meeting go to discussion; reciting the pack is the classic
failure. Rule of thumb: presented slides ≤ (slot in minutes × 0.25) ÷ 2. In a
30-minute slot, present slides 2, 3, the options and the financial impact,
then leave the closing on screen. Everything else is reserve for questions.

**Budget the pre-read in pages.** A reader familiar with the subject reads at
best about 30 dense pages an hour (Board Intelligence): a realistic 15 to 20
minute COMEX pre-read is 7 to 10 dense pages. Write fewer pages, not smaller
type.

## 4. Arcs

### Arc A, decision first (default: COMEX, CODIR, business case, internal proposal)

Minto's pyramid gives the order (answer on top, situation, complication,
resolution under it); the UK ministerial submission gives the first page.

| # | Role | Content note | Composition |
| --- | --- | --- | --- |
| 1 | `cover` | Decision and body named: "Refonte du CRM : décision du COMEX du 4 décembre"; status "Pour décision", owner, version | `standard/titre` (body and date in `eyebrow`); `title-image` only if the photo is proof |
| 2 | `ask` | The yes/no sentence, options in one line each (status quo included and costed), recommendation, now vs conditional commitment, reversibility, cost of delay, deadline | Free slide (see tip 1); fallback `takeaway-list` (insight 118 chars + 3 points) |
| 3 | `summary` | Situation, complication, resolution in 3 to 5 assertions, each one the title of a slide that follows, in order, each with a figure | `content-text` (title 114, 2 to 4 points); free slide for 5 assertions with sub-evidence |
| 4 | `context` | Scope, method, assumptions: sources, period, out of scope, the assumptions that move the answer, who validated them. Early for French rooms, appendix for US | `content-two-cols` or `checklist` |
| 5 | `key-figure` | Why now: the cost of the status quo, its source and trajectory | `big-number` (number "2,4", "M€ par an" in label) or free slide |
| 6 | `comparison` | 3 or 4 real options including status quo or do-minimum, scored on 4 to 6 criteria the decider set; recommended column in accent | Free `table` (matrix); `standard/tableau` only for 3 columns; `comparison` only for exactly two options |
| 7 to 8 | `chart` / `table` | One assertion per slide, one exhibit that proves it, source line under it | `standard/graphique` or free `chart`; free `table` |
| 9 | `chart` | Financial impact: investment, gains, payback, low and high case, tranches and release conditions | Free `chart` (waterfall built as stacked bars) + sensitivity `table`; `case-study` result_value (10 chars) for one headline |
| 10 | `risks` | Pre-mortem: three likeliest causes of failure, probability, impact, mitigation, owner; worst case costed | Free `table`; `checklist` if short |
| 11 | `plan` | Milestones, governance, tracked indicators, stop criteria ("point d'arrêt au 6e mois") | `roadmap` (title 45: move the message to the eyebrow or compose free) or `timeline` |
| 12 | `closing` | Exact resolution text, three dated next steps with owners, next checkpoint | `standard/cloture` |
| A | `appendix` | Divider, then detailed data, method, objection FAQ, glossary | `section-divider`, then `standard/tableau`, `standard/graphique`, free slides |

### Arc B, complication first (the audience does not yet see the problem)

When the decision makers do not perceive the problem, an ask on slide 2 looks
arbitrary. Swap: `cover`, `key-figure` (cost of inaction), `insight` (why it
happens), then `ask`, `summary`, and Arc A from `context` onward. The ask
still arrives by slide 4.

### Arc C, consulting restitution

`cover`, `ask`, `summary`, `context` (the client's question in their words),
`context` ("ce que nous avons fait": interviews, sites, data; it establishes
legitimacy), then 3 to 5 chapters, each a `section` whose title is the
argument followed by 2 to 4 `chart` / `table` / `case` slides; then
`comparison`, `plan` (roadmap, quick wins), `risks`, `team` (implementation
governance), `closing`, `appendix`.

**Variant adjustments.**

- **Business case**: organise the body along the UK Green Book's five
  questions: should we change, which option is worth most against status quo
  and do-minimum, can we buy it, can we fund it, can we deliver it. Add an
  outside view (at least six comparable projects) and an ask in tranches.
- **Board pack**: labelled agenda (information / discussion / decision,
  minutes each); CEO letter (highlights and lowlights side by side); KPIs vs
  plan in a stable template; 2 to 4 discussion topics written as questions
  with management's position, alternatives and the help asked; one page per
  resolution; closed session; appendix with a glossary.
- **Framing note**: `cover`, `ask` (go / no go under conditions), `problem`,
  `context` (measurable objectives), `table` (scope: in, out, to arbitrate;
  the key slide, it prevents the conflicts of month six), `plan`, `team`
  (governance in RAPID form: one recommends, one decides, others are
  consulted or execute), `key-figure` (budget), `risks` (and assumptions),
  `closing`.

## 5. Must carry, and evidence expected

**Must carry**, or the deck fails:

- one sentence the decider can answer yes or no, with a date;
- a **costed status quo** or do-minimum (without it, the recommendation is
  compared with nothing);
- at least two credible alternatives besides the status quo, no straw man;
- a clear recommendation: "nous recommandons", "we recommend";
- amount committed now and amount conditional, payback, low case;
- reversibility and the cost of delay;
- the worst case, stated and costed;
- owner, date and indicator for the next step.

**Evidence expected**: the cost of inaction with source and trajectory (why
now); a source line under every exhibit and the finance validation named on
the assumptions slide (the numbers hold); a reference class of comparable
projects and a low case (the base case is not optimistic); milestones, owners
and stop criteria (it can be delivered).

When a figure is missing (status quo cost, low case, payback), write `XX`,
keep the slide, and list it at delivery: the gap is information for the user.
Never fill it with a floating statistic such as "70 % of transformations
fail", which has no solid empirical basis; one dubious figure discredits all
the others in a decision deck.

## 6. Density by mode

These are **boardroom** decks, not ballroom decks (Abela): 2 to 20 people,
pages read and written on. Mixing the two registers is the common error.

| Mode | Words per body slide (excluding title) | Pace | Notes |
| --- | --- | --- | --- |
| Presented | ≤ 50 | Presented slides only, about 2 min each | Detail in speaker notes and appendix |
| Pre-read (sent) | ≤ 180; above 250, suggest a memo | 2 min of reading per dense page | Full sentences, sources on the slide, page numbers |
| Both (default) | Same title and exhibit for both; commentary in a reading zone or in notes | Present a quarter of the slot | Do not produce two diverging versions |

The `ask` slide is the most legible of the deck, not the densest. Round for
projection ("1,8 M€", not "1 784 312 €"); exact values go to the appendix. A
consulting deliverable read by absentees is a slidedoc (Duarte): dense but
structured, readable at the reader's pace.

## 7. Titles

A full sentence, conjugated verb, the conclusion and its figure, two lines
at most. Never name the analysis ("Analyse des options"); say what it
concludes. Fake message titles ("Plusieurs facteurs peuvent influencer la
décision") have the form without the content.

| French | English |
| --- | --- |
| Nous vous demandons d'approuver la refonte : 1,8 M€ sur 18 mois, avant le 15 décembre | We ask you to approve the rebuild: €1.8M over 18 months, by 15 December |
| Le statu quo coûte 2,4 M€ par an d'ici 2028 | Doing nothing costs €2.4M a year by 2028 |
| Trois options étaient crédibles ; seule la refonte progressive tient le budget et le délai | Three options were credible; only the phased rebuild holds budget and timeline |
| Le projet se rembourse en 18 mois, 30 mois dans le cas bas | The project pays back in 18 months, 30 in the low case |
| Premiers résultats mesurables au 3e mois, point d'arrêt possible au 6e | First measurable results in month 3, a stop point in month 6 |

French titles run 60 to 110 characters: use long title budgets
(`content-text` 114, `case-study` 106, `content-two-cols` 102, `checklist`
95) or a free slide; never cut a message into a topic to fit `comparison`
(47) or `roadmap` (45). Formal "vous", "délai de retour" rather than
"payback", French typography ([writing.md](../writing.md)).

## 8. Design register

- **Sober, editorial, never poor.** Strength comes from hierarchy, accent and
  one large figure, not decoration. A plain bulleted list on a light template
  reads as bland: stage the figure on `ask` and `key-figure`, set the
  recommended option apart with an accent block.
- **Images: almost none.** A photo earns its place only as proof (the site,
  the product, the prototype); a handshake on the decision slide weakens
  credibility. Avoid the eight image-required compositions unless you hold a
  proof image.
- **Data: the title's verb picks the chart** (Zelazny). Write the message,
  find the comparison it implies, then the form:

| Title verb | Comparison | Form |
| --- | --- | --- |
| represents, weighs, accounts for | Part of a whole | 100 % stacked bar, or pie with ≤ 6 slices |
| exceeds, ranks first, lags | Ranking | Horizontal bars, sorted |
| grows, falls, recovers | Change over time | Columns or line |
| concentrates, most of | Distribution | Histogram |
| rises with, depends on | Correlation | Scatter plot |

  For a business case the **waterfall** (current cost, gain per lever, target
  cost) is the key exhibit; for a board, a **plan / actual / variance /
  comment** table beats any chart. For non-technical decision makers, a
  sourced chart before a table.
- **Highlight one series**, the one the title comments, in the accent color;
  everything else grey.
- **Separate fact from opinion visibly**: sourced findings in one zone, "ce
  que nous en concluons" / "what we conclude" in another (a rule of the UK
  submission guide).
- **Audience**: French committee, sober and readable dense; US or
  international board, figures staged larger, method in appendix.
- **Status mark** in a corner on every slide ("Pour décision", "Confidentiel",
  "Document de travail") and page numbers on any sent deck. Never leave
  "Draft" or "v0" on a final version.

## 9. Dynamics

- **Rhythm** belongs to the meeting: few presented slides, long discussion.
  No `breath` slides (padding to a committee); `section` only above about 15
  slides and before the appendix.
- **Silent reading.** When the culture allows it, suggest opening with 5 to 10
  minutes of silent reading of slides 2 and 3, then questions (the Amazon
  memo practice).
- **Reveals**: at most one, the recommended column of the options matrix,
  live only. Never on the `ask` slide, which must be complete on paper.
- **Transitions**: if `deck capabilities --json` advertises transitions, a
  plain fade or none; motion reads as salesmanship here.
- **Speaker notes**: the sentence to say, the expected objection and the
  appendix slide that answers it, who raised it in pre-meetings, the exact
  figure behind each rounded one; on the `ask`, the fallback if the room says
  no (tranche, pilot, delegation).

## 10. Closing slide

The `closing` slide stays on screen during the whole discussion. It carries:

1. the **exact text of the resolution**, as it will appear in the minutes
   (numbered sub-points if nested);
2. **three dated next steps**, each with one owner;
3. the **date of the next checkpoint** and the indicator watched;
4. optionally, the cost of postponement and the next available slot.

Never "Merci" or "Questions ?". Board: resolutions, then closed session.

## 11. Non-obvious moves

1. **Make slide 2 sufficient to decide.** Model it on the UK ministerial
   submission: issue in under 100 words, a recommendation answerable yes or
   no, timing, "do nothing" costed. Compose it free: the yes/no sentence on
   top, one line per option (recommended in accent), then four labelled
   cells: "Engagé maintenant", "Engagement conditionnel", "Réversibilité",
   "Coût d'un report". A busy decider stops after slide 3 and must still vote.
2. **Write the ghost deck first**: titles only, in order, read aloud. If they
   do not tell the story, no design will. The summary is then the table of
   titles: each assertion on slide 3 is a later title, same order.
3. **Show the process, not only the analysis.** In a large self-reported
   study of investment decisions, process quality mattered about six times
   more than the amount of analysis (Lovallo and Sibony). Make the process
   visible: real alternatives, a worst case, objections answered in advance.
   Run the decider's twelve questions (section 13) on your own deck; each
   objection gets a slide, a line or an appendix FAQ entry.
4. **Criteria come from the decider.** Score options on the criteria they
   stated or validated beforehand, not on those that flatter the
   recommendation. Name where the criteria came from under the matrix.
5. **Conviction on the answer, honesty on the uncertainty.** Projected
   confidence gets plans approved more often than exposed risk, which is
   exactly what should alarm a decider. Say "nous recommandons" plainly, and
   give ranges, a low case and the worst case: it also protects the decider.
6. **Say whether it can be undone.** A reversible decision does not deserve
   the heavy process of an irreversible one (Bezos's type 1 and type 2).
   Saying so can turn a hard vote into a quick delegation; offer that.
7. **Ask in tranches.** A first amount now, the next released on a named
   condition at a named date: a visible stop point makes a yes cheaper.
8. **Principles early for a French room.** French audiences tend to reason
   principles first: keep the answer on slide 2, put scope, method and
   assumptions right after the summary, leave time for debate. "Answer, then
   how we reasoned, then proof" satisfies both habits; an objection there
   signals engagement, not hostility. For a US room, method goes to appendix.
9. **Bad news early, and before the meeting.** Directors often find
   management not frank enough. Announce a major negative before the session,
   place it early, explain negative variances more than positive ones.
10. **Pre-sell one to one.** The deck formalises an agreement already built
    (nemawashi); objections heard in pre-meetings go into the deck, since they
    will return in the room. Ask the user who is against; write for them.
11. **Write the announcement now.** A decision hard to explain may be a bad
    one (UK submission guide; Amazon's press release first): one line "how we
    will announce it" in the notes tests the recommendation.
12. **Pre-mortem in one slide.** "Dans 18 mois, le projet a échoué : voici les
    trois causes les plus probables et ce que nous faisons dès maintenant."
    Concrete causes beat generic risk categories.
13. **Separate decision and execution.** The decision meeting welcomes
    dissent; the execution meeting moves together. The operational plan goes
    to the appendix; the kickoff deck never reopens the vote.

## 12. Typical failures and the fix

| Failure | Fix |
| --- | --- |
| Decision buried on slide 18 of 20, after the diagnosis | Ask on slide 2; the thinking order is not the telling order |
| Summary that announces ("Ce document présente...") | Assertions that conclude, each mapped to a slide |
| Balance without recommendation: pros and cons, no preference | State the user's recommendation; if unknown, propose one marked as a hypothesis to validate |
| Inconsistent figures (1,8 M€ in the summary, 1,75 M€ later) | One value per label across the deck |
| Vital caveat buried under a reassuring title (the Boeing slide on the Columbia foam strike) | Put the caveat in the title or on its own slide |
| Generic risks ("change management risk") | Probability, impact, mitigation, owner, or remove |
| Symmetric, interchangeable structure (three pillars, three cards, equal length) | Uneven, specific content; a generic deliverable is the worst reproach to advice |
| Board deck reciting activity by function | Labelled agenda, 2 to 4 discussion questions with management's position |

## 13. Checks before delivery

Complements [rubric.md](../rubric.md).

- [ ] A decision verb ("approuver", "valider", "arbitrer", "autoriser",
      approve, authorise) or "we recommend / ask" appears in the first three
      slides.
- [ ] One decision slide; at most three numbered sub-points.
- [ ] Slide 2 alone is enough to vote (everything listed in section 5).
- [ ] Summary assertions match later slide titles, in order.
- [ ] Every chart or figure table has unit, period and source; every money
      figure has its unit and, in a business case, "HT" or excl. VAT stated.
- [ ] Same label, same value everywhere (budget, payback, amount requested).
- [ ] No figure cited on the ask slide exists only in the appendix.
- [ ] Presented slides ≤ slot × 0.25 ÷ 2 min; pre-read pages ≤ reading
      minutes ÷ 2.
- [ ] French audience: scope, method and assumptions slide within the first
      four or five.
- [ ] No side topic, no "for information" slide in the body.
- [ ] Glossary if more than five acronyms; status mark and page numbers on a
      sent deck; no "Draft" on a final.
- [ ] The decider's twelve questions (Kahneman, Lovallo, Sibony, adapted)
      each find an answer in the deck or its appendix FAQ: self-interest of
      the team; love of its own plan; dissent heard; a vivid analogy driving
      the diagnosis; credible alternatives; what we would want to know in a
      year and can get now; where the numbers come from; a past success
      transposed without proof; anchoring on an earlier decision; base case
      too optimistic; worst case severe enough; team too cautious.
- [ ] Closing carries the resolution text and three dated, owned next steps.
- [ ] Delivery message lists `XX` values, unvalidated assumptions and the
      objections you expect but could not answer.

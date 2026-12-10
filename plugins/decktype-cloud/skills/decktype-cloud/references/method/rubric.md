# Editorial self-review before delivery

Run this review **once**, at the moment the skill already reads the contact
sheet (`deck check mon-deck.deck --out check --json`, then `check/sheet-1.png`
and the other sheets it lists). Do not add a render loop for it: answer from
the sheet, the `deck check` report, the slide titles and the plan. Fix what
fails, or keep it deliberately and say why in the delivery message.

Three rules frame it:

- **The user's explicit request wins over any finding.** If they asked for an
  agenda, a "Merci" slide, bullets or a given order, keep it; mention the cost
  once if it is real (see [core.md](core.md), section 1).
- **Lint passing does not mean the rubric passes.** `deck lint` has an
  `editorial` family (`closing_courtesy`, `placeholder_left`, `emoji`,
  `repeated_template`) that catches a few mechanical defects. It cannot judge
  an argument, a title, a source or a register. A clean lint on a deck of topic
  titles is still a failed deck.
- **The playbook's exceptions come first.** Before the twelve questions, write
  down what the playbook of this deck deliberately does differently, and
  apply each question through it. Examples: reporting keeps fixed descriptive
  headers and repeats the same template on purpose; a read or "both" deck is
  denser than a presented one; a decision arc may place the ask on slide 4
  after a costed status quo; training repeats questions on purpose (retrieval)
  and may end on application rather than on a recap. A finding that only
  contradicts a documented exception is not a failure. Then run the
  playbook's own "Checks before delivery" with this list.

To read the titles in order, take them from the bundle itself:
`unzip -p mon-deck.deck deck.json`, then for each slide the slot that carries
its message on a bound slide (often `title` or `titre`, but also `text`,
`insight`, `quote`, `phrase`: check the template's slots) and the topmost text
element on a free slide. `deck inspect --json` gives slots of bound slides but
only counts for free elements, so it is not enough on its own. Write the
titles one per line in your working notes; several questions use that list.

## The twelve questions

### 1. Do the titles alone tell the argument?

- **Check**: read the title list top to bottom, nothing else. A colleague who
  sees only these lines must be able to restate the conclusion and its main
  supports.
- **Fails when**: titles name topics ("Marché", "Our team", "Résultats T3"),
  the story jumps (two consecutive titles with no logical link), or the
  conclusion appears nowhere. Legitimate exceptions: `cover`, `section`,
  `quote`, a deliberate opening question, `appendix`.
- **Fix**: rewrite each content title as a sentence with a conjugated verb
  stating what the slide proves (see [writing.md](writing.md)). If no sentence
  comes, the slide has no job: cut it or move it to the appendix. When the
  message title exceeds the composition's budget, switch to a composition with
  a longer title (`content-text`, `case-study`, `content-two-cols`,
  `checklist`, `checklist-image`) or a free slide; never shorten the message
  back into a topic.

### 2. Is the answer, or the ask, in the first two or three slides?

- **Check**: for decks meant to convince or decide (investor pitch, sales,
  decision, reporting), slide 2 or 3 states the recommendation, the ask or the
  main finding. Training and keynotes follow their own arcs (promise or
  pre-questions first); skip this check there.
- **Fails when**: the reader must reach slide 9 to learn what is proposed, or
  the opening is an agenda, a "who we are" or a context recap.
- **Fix**: add a `thesis` or `summary` slide in position 2 that states the
  answer and its two to four supports; move context after it. For a French
  committee, follow it quickly with the method or assumptions slide.

### 3. Does each content slide carry one message?

- **Check**: on the sheet, each slide shows one focal point; its title has at
  most one "and" joining two claims and one main verb.
- **Fails when**: a title like "Costs fell and the team grew and we launched in
  Spain", a slide mixing a chart and an unrelated list, or two evidences
  fighting for the eye.
- **Fix**: split into two slides, one message each. Exception: a read deck or
  an expert audience may group items that must be compared side by side.

### 4. Does every figure carry its unit, period and source?

- **Check**: on each slide with a number, find the unit, the period or date,
  the perimeter when ambiguous, a comparison point (target, previous period,
  competitor) and the source, on the slide or in its footer. In a presented
  deck, the source may sit in the speaker notes.
- **Fails when**: "+42 %" with no base or period, a market size with no source,
  a chart without axis unit, a total that does not match its parts.
- **Fix**: add the missing element in the label or footer (source line at a
  legible size, never smaller than the floor in [design.md](design.md)); round
  figures in titles and keep precision in the appendix. When the user did not
  supply the unit or source, write `XX` and list it.

### 5. Is every fact traceable, and every gap marked `XX`?

- **Check**: classify each figure, name, quote, logo, date and result as
  supplied, researched, computed or assumed ([core.md](core.md), section 6b).
  Supplied facts match the user's material; researched ones show source and
  year on the slide and appear in your delivery list; computed ones show
  their inputs; assumptions are labelled. Search the deck text for `XX` and
  confirm each appears in your delivery list. Check that every real client
  name or logo has the user's consent.
- **Fails when**: a plausible number appears with no source, a researched
  figure has no year or comes from an unidentifiable page, a user's own
  business figure (revenue, traction, prices, results) was estimated or
  researched, a testimonial is paraphrased into a quote, a logo wall uses
  brands nobody approved, or a `XX` is left in the deck but missing from the
  message.
- **Fix**: source and date the researched value or replace it with `XX`;
  replace any estimated user figure with `XX`; anonymize the client by sector
  and size; delete the fake quote. `placeholder_left` in lint lists remaining
  placeholders: every one must be in the delivery message.

### 6. Does the evidence match the strength of each claim?

- **Check**: for each strong claim ("the market leader", "halves the cost"),
  find the proof on the same slide or the next. Apply the substitution test:
  would this sentence stay true for any other company or project?
- **Fails when**: superlatives with no data, a single anecdote supporting a
  general rule, a chart that does not show what its title says, or generic
  sentences ("We put the customer at the heart of everything").
- **Fix**: either bring the proof (chart, `case`, `key-figure`, `quote`) next
  to the claim, or soften the claim to what the material supports. Replace a
  generic sentence by the specific fact only this company has.

### 7. Does the density fit the delivery mode?

- **Check**: count body words (title and source excluded) on the densest
  slides. Presented: about 30 to 40 words at most, keywords not sentences.
  Read: up to 100 to 150 words if the hierarchy is clear. Both: a light body,
  conclusions in titles, detail in notes and appendix. Silent reading runs at
  about 200 words a minute in French: 40 words keep a room reading, not
  listening, for over ten seconds.
- **Fails when**: paragraphs on a presented slide, one-liners with no
  explanation in a deck that will be sent and read alone, or dense presented
  slides with empty speaker notes.
- **Fix**: presented, move sentences into `notes` and keep the assertion and
  the evidence; read, write full sentences and add explicit transitions; both,
  add an appendix after the `closing` for the detail.

### 8. Does the closing slide carry takeaways, decision or next step?

- **Check**: the last slide before the appendix is a `closing` with the two or
  three things to retain, or the decision requested, and a dated next step
  with its owner. A contact line may sit on it.
- **Fails when**: "Merci", "Thank you", "Questions ?", a logo alone, or a
  closing that introduces new material. `closing_courtesy` catches the pure
  courtesy case.
- **Fix**: rebuild it with `takeaway-list` (insight plus two or three
  supports), `cta-image` (action and contact), `standard/cloture`, or a free
  slide. If the user wants a thank-you, keep it after a real closing, or put
  the thanks in a small line on the closing.

### 9. Does the visual register fit the use and audience, with rhythm?

- **Check**: look at the sheet as a whole, at thumbnail size.
  - Register: sober editorial for French corporate audiences (but never poor);
    rich and maximalist for US audiences and showcase decks; a published chart
    before a table for non-technical readers.
  - Variety: no run of more than three or four slides on the same composition
    unless it is a deliberate series (reporting pages, case portfolio);
    `repeated_template` flags it.
  - Images: each one explains, proves or sets a deliberate mood; a coherent
    photo set reused by section rather than random stock.
  - Rhythm: dark and light slides alternate; key figures, `breath` and
    `section` slides break long runs; never two dark full-frame statements in
    a row right after a dark cover.
- **Fails when**: the sheet reads as a grid of identical light list slides, or
  every slide shouts with the same dark full-bleed treatment, or the images are
  interchangeable decoration.
- **Fix**: recompose the flattest slides (see
  [anti-patterns.md](anti-patterns.md), "Flat light list slide"): veiled
  full-bleed photo with white title and figures or cards on top, a staged
  `key-figure`, a `before-after`, a chart with one highlighted series. If the
  CLI advertises `layout.variants.review`, compare variants before choosing.
  Details in [design.md](design.md) and [dynamics.md](dynamics.md).

### 10. Is every word legible in the real delivery conditions?

- **Check**: body text in a presented deck at about 36 Decktype units (18 pt
  PowerPoint) or more, sources and axis labels at 24 units or more; contrast
  at least 4.5:1 for small text; text on photos sits on a calm area or a veil;
  no long runs of capitals or italics; chart labels readable on their bars.
  `deck check` reports contrast on plain backgrounds and on the slide's
  `background_image`, but not over a photo placed as an image element: judge
  text on photos yourself on the sheet, then at full size.
- **Fails when**: a caption disappears into a busy photo, light grey sources
  are unreadable, a label sits in white on a pale bar, a phone reader would
  have to zoom on key figures.
- **Fix**: add a dark translucent rectangle under the text, move the text to
  the calm area, enlarge or cut words, darken the label. For video delivery,
  keep text out of the corners and larger still.

### 11. Is the deck consistent from slide to slide?

- **Check**: on the sheet, titles sit at the same height, margins are equal,
  the same entity keeps the same color everywhere, chart styles match, the
  language's typography is applied (French: non-breaking spaces before `%`,
  `€` after the number, decimal comma, quotation marks « »; English: its own
  conventions). Eyebrows, if used, follow one logic.
- **Fails when**: a title jumps between slides, text touches an image edge or
  the slide border, "Plan B" is blue on one chart and orange on the next,
  "1.8M€" and "1,8 M€" coexist.
- **Fix**: realign to the composition's positions, restore breathing margins
  around framed text, unify colors per entity, normalize number formats.
  Variety comes from changing composition when the content type changes, not
  from drifting positions.

### 12. What would the toughest person in the room attack first, and is it answered?

- **Check**: name that person (the CFO, the investment partner, the buyer's
  IT lead, the skeptical trainee) and write their first objection in one
  sentence. Then look for its answer in the deck or the appendix.
- **Fails when**: the obvious objection (price, risk, "why not do nothing",
  data quality, competition) is absent, or named without a reply, which
  persuades less than not naming it.
- **Fix**: add a `risks` slide, a `comparison` that includes the status quo,
  or an `appendix` slide answering it, placed after the `closing`. Prepare one
  appendix slide per foreseeable question when the use calls for it.

## Delivery message checklist

Write a short message, in the user's language, that contains:

- **The path** of the `.deck` file (and exports if any).
- **One line per slide**: number, role and title (the title list from
  question 1 serves here). For long decks, group by section.
- **What remains to confirm**: every `XX` with its slide number, sources to
  verify, images to replace (stock or generated placeholders), client names
  used with or awaiting consent.
- **The assumptions made**: use, delivery mode, audience, duration, language
  register, when the user did not state them, in one line, so they can be
  corrected.
- **Deliberate departures**: any rubric finding kept because the user asked
  for it, or any method default you overrode, in one sentence each.

Keep it short. Do not narrate the build; do not paste the rubric.

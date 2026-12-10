# Writing for slides

Read this file when you write or rewrite the words of a deck: titles, body
text, figures, speaker notes. It assumes [core.md](core.md). Structure and
the order of messages are in [storytelling.md](storytelling.md); sizes,
hierarchy and layout in [design.md](design.md).

Writing is where an assistant's deck is most easily recognised as generated.
The fix is not style but discipline: one claim per title, a verb that carries
it, a number with its reference point, and plain words.

## 1. Message titles

### Form

A message title is one sentence that states what the reader must conclude
from the slide. "Chiffre d'affaires 2026" is a topic; "Le chiffre d'affaires
a doublé grâce aux contrats annuels" is a message. Students recalled the
assertion placed in a sentence title better than with topic titles (79% vs
69%, Alley and colleagues, about 740 students); eye-tracking shows the title
is where attention lands first on a chart (Borkin and colleagues).

Write every body title so that it:

- **is a complete sentence with a conjugated verb in the active voice.** The
  verb carries the meaning: "double", "freine", "coûte", "dépasse", "cuts",
  "overtakes". Empty verbs ("présenter", "faire le point sur", "overview")
  and labels ("Focus", "Zoom sur", "Point d'étape", "Key insights") are
  topics in disguise.
- **makes one claim.** Two "et" or two main verbs mean two messages, hence
  two slides. A subordinate clause that explains the claim is fine ("grâce
  aux contrats annuels"); a second, independent claim is not.
- **holds on two lines at most.** In French that is usually 8 to 15 words,
  60 to 110 characters. English runs shorter for the same claim.
- **carries a rounded number and its reference point when the slide has
  one**: "+42 % en un an", not "1 387 412 €". A number without comparison
  (target, previous period, competitor, status quo) means nothing.
- **is true of the evidence below it.** The body proves the title, nothing
  more (see "vertical logic" in [storytelling.md](storytelling.md)). If the
  chart shows a plateau, the title does not say "accélère".
- **uses the verb to pick the chart.** "Représente" or "pèse" calls for a
  part-of-whole; "dépasse" for a ranking; "progresse" for a time series;
  "se concentre" for a distribution; "augmente avec" for a correlation
  (Zelazny). See [design.md](design.md).

If you cannot write the sentence, the slide has no reason to exist yet:
either you do not know what it proves, or it proves nothing (Alley). Cut it or
go back to the user's material.

### When a topic title is acceptable

| Slide | Title form |
| --- | --- |
| `cover` | Subject and promise, can be a noun phrase; in a decision deck it names the decision and the body ("Refonte du CRM : décision demandée au COMEX du 4 décembre") |
| `section` | Short chapter name, or better a claim; the eyebrow or index carries the number |
| `quote` | The quote itself is the message; no title, or a one-line framing |
| `appendix` | Descriptive reference titles are fine ("Annexe B : hypothèses de volume par région") |
| Fixed reporting headers | A recurring report keeps the same headers period after period on purpose; put the message in a commentary line or the summary slide, not by renaming the page |
| A deliberate opening question | Allowed once, in an opening, for an audience you must hook (see [storytelling.md](storytelling.md)) |
| `breath` | A single word, an image, a short statement |

Everything else carries a message title.

### Fitting a message title into a composition

Premium compositions have measured title budgets, many of them shorter than a
French message title. The figures below are **indicative nominal
measurements**, not limits: measured on one reference brand style, at the
nominal sizes, before premium fitting (which may shrink text to make it fit).
Another font or size changes them. Measure on the actual theme with
`deck templates show premium/<id> --deck <file> --json`, then check on the
render both the line count and the final font size: a title that "fits" by
shrinking to body size has not fitted. Never shorten the message into a topic
to make it fit. In this order:

1. **Choose a composition whose title zone holds the message at a
   comfortable size.** Long nominal title budgets (characters / lines):
   `checklist-image` 116 / 2, `content-text` 114 / 4, `case-study` 106 / 2,
   `content-two-cols` 102 / 2, `checklist` 95 / 5. The line count matters as
   much as the characters: `content-text` reaches 114 only over four lines,
   which breaks the two-line rule of section 1; a two-line title there holds
   far fewer characters, so measure it. A message can also be the main text of a
   role that has no title: `statement` text 123, `takeaway-list` insight 118.
2. **Tighten the sentence without losing the claim.** Drop adjectives and
   adverbs, replace a clause by a number, use a shorter verb, move the
   period or the scope into the eyebrow ("T3 2026" in the eyebrow, the claim
   in the title). Check the result is still a sentence with a verb.
3. **Compose a free slide** with a title text box of the width you need,
   following [design.md](design.md).

Short budgets to watch (characters / lines): `stats` 40 / 1, `card-grid`,
`timeline`, `roadmap`, `process` 45 / 1, `comparison` 47 / 1, `loop` 48 / 1,
`three-pillars` 51 / 1, `matrix-2x2` 53 / 1, `before-after` 54 / 1,
`method-image` 55 / 2, `section-divider` 58 / 2, `title-image` 64 / 4,
`image-full` 70 / 3. For `standard` templates, read the budget with
`deck templates show standard/<id> --deck <file> --json`.

A 45-character French message exists ("Le churn a baissé de moitié en un an",
37 characters), so try step 2 before abandoning a composition you need for
its body. But a truncated message ("Baisse du churn") is a failure.

## 2. The title-reading test

Before building, and again on the contact sheet:

1. List the titles in order, nothing else (from the outline, or slide by
   slide).
2. Read them aloud in one go. They must tell the argument and its
   conclusion. A reader who sees only them gets the answer, the reasons and
   the request.
3. Check each title follows from the previous one or opens a new branch
   announced earlier. A title that could be moved anywhere is a topic.
4. In a deck with a `summary`, its points are the titles of the slides that
   follow, in the same order. This can be checked mechanically.
5. Remove any slide whose title repeats a neighbour's claim; merge or cut.

A deck that fails this test is not fixed by design.

## 3. Body text

### Density by mode

| Mode | Body text (excluding title and source) | Form |
| --- | --- | --- |
| Presented | About 30 to 40 words at most; often under 15 | Keywords extracted from the speech, a figure, a label on a diagram |
| Read | Up to 100 to 150 words when the hierarchy is clear | Full sentences, connectors written out ("donc", "en revanche"), source on the slide |
| Both | Presented density on the slide | The read version lives in the message titles, the annotations and sources on the slides and the appendix; notes travel only in the PowerPoint file (see section 8) |

Why: in French, silent reading runs at about 214 words per minute
(Brysbaert). Forty words take some eleven seconds during which the audience
reads instead of listening. A few keywords on screen help; a paragraph read
aloud by the speaker hurts. Text slightly reworded from what the speaker says
works as well as or better than identical text; a full transcript does not.

### Lists

- **Use a list only for items of the same kind**: three causes, four steps,
  five criteria. A list that mixes the decisive fact with an anecdote puts
  them at the same level; bullets rank nothing. If one item matters most,
  it becomes the title or its own slide.
- **Three to five items.** Working memory holds about four chunks (Cowan);
  most published decks exceed four items per list (Kosslyn and colleagues).
  Six items or more: group them, or split the slide.
- **No list of one.** A single bullet is a sentence. Two items are a
  comparison or a pair; consider `content-two-cols` or `comparison`.
- **Parallel grammar.** All items start the same way (all verbs in the same
  form, or all noun phrases) and have similar length. "Former les managers,
  outiller les équipes, mesurer l'usage", not "Formation des managers,
  outiller les équipes, la mesure".
- **One line each in presented mode, two at most.** Sub-bullets on screen
  signal a slide that should be two slides, or a table.
- **Number the items when order matters** (steps, priorities), otherwise not.
- **Not every slide is a list.** A deck where most slides are lists reads as
  flat and as generated. Prefer a claim title plus one piece of evidence
  (chart, image, figure, diagram).

### Sentences

- One idea per sentence; on a slide, keep sentences under about 20 words.
- Active voice, and **say who acts**. "Nous formons vos 40 managers en trois
  sessions" tells the reader who does what; "Formation des managers" does
  not. In an offer or a plan, every section title names the actor ("Nous
  construisons l'outil avec votre équipe", "Your team owns the model from
  month 3"). Add one summary slide that says in one sentence what the
  provider takes on.
- Remove fillers: "il est important de noter que", "en effet", "afin de
  permettre de", "it is worth noting that".
- Address the audience directly when the register allows it: "vos équipes"
  rather than "les équipes", "your churn" rather than "churn". The
  conversational style improved learning strongly in pedagogical studies
  (Mayer); it costs nothing elsewhere.
- Separate fact from interpretation. On a slide that carries both, make the
  difference visible: the sourced finding, then "Ce que nous en concluons".

## 4. Numbers

Each figure on a slide carries:

| Element | Example | Why |
| --- | --- | --- |
| Unit | "k€", "ETP", "jours", "%" | A bare number is ambiguous |
| Period or date | "T3 2026", "sur 12 mois glissants", "au 30 novembre" | Without it the reader cannot compare |
| Scope | "France, hors grands comptes" | Avoids the question "sur quel périmètre ?" |
| Source | Under the exhibit: "Source : CRM interne, extraction du 2 décembre 2026" | Answers "d'où ça vient ?" before it is asked; mandatory in read mode |
| Reference point | "vs 2,1 M€ en 2025", "objectif : 3 M€", "moyenne du secteur" | Every chart is a comparison (Zelazny) |

Put unit and period once in the chart title or subtitle, not on every label.
A researched figure carries its source and year on the slide; a computed one
shows its inputs; an assumption is labelled "Hypothèse". When a figure has no
source at all, write `XX` and list it at delivery (see [core.md](core.md),
section 6b).

**Rounding.** Two or three significant digits in titles and on presented
slides: "2,4 M€", "37 %", "1 200 clients". Keep full precision in the table or
the appendix. Never show decimals that the decision does not need. Make sure
rounded parts still add up, or say "arrondis".

**Percentages and points.** A margin going from 12 % to 15 % rises by 3
**points**, which is +25 %. Write "+3 points" (or "+3 pts"), never "+3 %",
for a change in a rate. In English: "up 3 percentage points".

**Natural frequencies for risks and probabilities.** "1 client sur 5" is
understood better than "20 %" in conditional reasoning (Gigerenzer and
Hoffrage). Use them for risks, error rates, conversion.

**Make big numbers concrete**, with a comparison the user's data supports:
"1,2 M€ par an, soit le budget annuel de l'équipe support", "3 heures par
semaine et par commercial". Human scale makes a figure memorable; an
invented equivalence is an invented fact.

**Comparisons with a reference point.** Show the gap, not two numbers the
reader must subtract: "18 % sous l'objectif" rather than "Réalisé : 820 k€ /
Objectif : 1 M€" alone. For a business case, always compare with the status
quo, priced.

**Fit in compositions.** Value fields stay on one line and were measured at
a nominal size: about 5 characters for `big-number` and 4 for `stats` on the
reference style. A longer value ("1,8 M€") shrinks or sits badly: measure it
on the deck's theme (`deck templates show premium/<id> --deck <file>
--json`), check the rendered size, then choose. Options: `case-study` (result
value about 10 characters), the unit in the label ("1,8" with the label "M€
de marge supplémentaire" only if it stays readable), a free slide, or a form
of the number that holds ("x2", "37 %"). Never drop the unit to fit.

## 5. French typography

Decks in French follow French conventions; an English-style French deck reads
as translated or generated.

| Rule | Write | Not |
| --- | --- | --- |
| No-break space before `:` | `Résultat : +12 %` | `Résultat: +12%` |
| Narrow no-break space (or no-break space) before `;` `!` `?` | `Pourquoi maintenant ?` | `Pourquoi maintenant?` |
| French quotes with inner no-break spaces | `« coût de l'inaction »` | `"coût de l'inaction"` |
| Decimal comma | `1,8` | `1.8` |
| Thousands separated by a narrow no-break space | `12 500 clients` | `12,500` or `12.500` |
| Percent with a no-break space | `15 %` | `15%` |
| Currency after the number, no-break space | `1,8 M€`, `450 k€`, `2 Md€` | `€1.8M`, `1,8M€`, `2 B€` |
| Dates written out | `12 décembre 2026`, `T1 2027` | `December 12`, `12/12/26` in a title |
| Times | `14 h 30` | `14:30` in running text |
| Ordinals | `1er`, `2e`, `3e` | `2ème`, `2nd` |
| Capital on the first word and proper nouns only | `Plan de déploiement en trois phases` | `Plan De Déploiement En Trois Phases` |
| Accents on capitals | `État`, `À partir de janvier`, `ÉQUIPE` | `Etat`, `A partir de janvier` |
| Typographic apostrophe, consistent | `l’équipe` or `l'équipe`, one form throughout | a mix of both |

Use the no-break characters in the text you write into slots: U+00A0 for the
no-break space, U+202F for the narrow one. They prevent "%" or "?" from
falling alone at the start of a line. Month names, days and languages take no
capital in French ("lundi", "décembre", "français"). Avoid capitals on more
than a few words: long all-caps text reads slower. Abbreviations: "k€" in
lower case, "M€", "Md€" (or "Mds €" consistently), "ETP", "CA".

## 6. English typography

| Rule | Write |
| --- | --- |
| Decimal point, thousands comma | `1.8`, `12,500` |
| Percent attached | `15%` |
| Currency before the number | `$1.8M`, `€450K`, `£2B` |
| Dates | `December 12, 2026` (US), `12 December 2026` (UK); pick one per deck |
| Quotes | “double curly quotes” |
| Sentence case for message titles | `Churn halved after onboarding moved in-product` |
| No space before `:` `;` `!` `?` | `Result: +12%` |

Message titles are sentences, so sentence case, even in English. Title Case
belongs at most on the cover and section names, and only if the brand uses
it. Keep the serial comma or drop it, consistently.

## 7. Tone and register

- **French client decks use the formal "vous" by default.** Use "tu" only if
  the user, the brand or the existing deck does. The presenting organisation
  speaks as "nous".
- **A verifiable fact replaces an adjective.** "Le premier outil du marché"
  needs a source; "Utilisé par 1 200 cabinets" is a fact. French audiences in
  particular read superlatives ("révolutionnaire", "unique", "game-changing")
  as marketing. US audiences tolerate stronger promises, but still prefer a
  figure to an adjective.
- **Be affirmative on the recommendation, explicit on uncertainty.** "Nous
  recommandons l'option B" and "délai de retour : 18 mois, 30 mois dans le
  cas bas". Not a stack of hedges ("pourrait potentiellement contribuer à
  améliorer"): one condition, stated, is enough ("si le taux d'adoption
  dépasse 60 %").
- **Plain words.** "utiliser", "réduire", "lancer" rather than "capitaliser
  sur", "optimiser", "impulser". In French, French terms ("délai de retour"
  rather than "payback") unless the audience works in English jargon.
- **Define the two or three key terms** before the slide that combines them.
- **Match the speaker.** A sober executive does not get the words of an
  inflamed keynote. Read the user's own documents for their register.

## 8. Speaker notes

Every slide of a presented deck has notes, set in the slide's `notes` field.
In an outline, `speaker_notes` prepare them, but they do not become slide notes
by themselves: write them into each slide.

| On the slide | In the notes |
| --- | --- |
| The claim (title) | The spoken explanation of the claim |
| The evidence: chart, image, figure, keywords | The detail behind it: method, exact values, caveats |
| The source line | Fuller source if useful, and how the figure was computed |
| Nothing about transitions | The bridge sentence to the next slide, written out |
| Nothing anecdotal | The story, the example, the name of the customer if consented |
| | The likely question and its short answer, with the appendix slide number |

How to write them:

- **Full sentences in the speaker's voice**, written to be said. In French,
  speech runs at about 180 words per minute aloud (Brysbaert): a slide meant
  to last one minute holds at most about 150 to 180 words of notes. Shorter
  is better for a speaker who improvises: then give 3 to 5 lines of cues.
- **Start with the point**, then the support, then the bridge to the next
  slide.
- **Notes do not travel in every format.** `deck pdf` exports one page per
  slide, without notes; the PowerPoint export (`deck export`) keeps them. For
  a read or "both" deck delivered as PDF, make the slides stand alone
  (annotations, sources on the slide, appendix) or supply a separate reading
  document. Slides plus notes are the read version only when the PowerPoint
  file is what the reader receives.
- **Cue the delivery when it matters**: where to pause, when a build appears,
  what to point at.
- **Never paste the notes onto the slide.** If you are tempted, the slide is
  carrying the speech.

## 9. Words and tics to avoid

These read as machine-written and dilute the claim. Replace each with the
specific fact or the specific verb.

| Avoid | Why | Instead |
| --- | --- | --- |
| "Unlock", "Leverage", "Empower", "Supercharge", "Seamless", "Game-changer", "Revolutionize", "Next-level" | Generic promise, no content | The measurable effect: "Cuts onboarding from 6 to 2 weeks" |
| "Dans un monde où…", "À l'heure où l'IA transforme…", "In today's fast-paced world" | Generic opening that says nothing about this audience | The shift, the figure or the scene (see [storytelling.md](storytelling.md)) |
| "Levier", "booster", "incontournable", "véritable", "au cœur de", "clé en main", "solutions innovantes", "synergies", "notre ADN" | Consultant filler | The noun and the verb that name the action |
| Colon taglines on every slide: "Vision : …", "Notre approche : …", "Le résultat : …" | Turns every title into a label with a slogan attached | A plain sentence with a verb |
| Triads everywhere: three adjectives, three cards, three pillars on every slide | The rule of three applied mechanically sounds generated | As many items as the content has: two, four, one |
| "Ce n'est pas X, c'est Y" / "Not just X, but Y" | A rhetorical tic when repeated | State Y directly; keep the contrast once, where it carries the argument |
| "Et si… ?" titles in a series | A question is not a claim | One opening question at most, then claims |
| Eyebrows on every slide, oversized numbered indexes, thin accent rules on all slides | The visual equivalent of the triad; becomes a signature of generated decks | Use them where they mean something: section number, category |
| "Key takeaways", "Conclusion", "Next steps", "Merci", "Questions ?" as titles | Topic titles at the moment that matters most | The takeaway itself, the next step with its date (see `closing` in [storytelling.md](storytelling.md)) |
| Emoji | Lint `emoji`; read as informal or generated | Icons from the theme, with a label |
| Rhetorical intensifiers: "vraiment", "extrêmement", "truly", "incredibly" | Weaken trust | Delete |

## 10. Titles, before and after

| Before (topic or weak) | After (message) |
| --- | --- |
| Chiffre d'affaires 2026 | Le chiffre d'affaires a doublé grâce aux contrats annuels |
| Contexte | Vos équipes passent 6 heures par semaine à ressaisir les commandes |
| Analyse des options | Seule la refonte progressive tient le budget et le délai |
| Notre solution | L'outil saisit les commandes à la place de vos équipes, sans changer d'ERP |
| Planning | Premiers gains mesurables au troisième mois, point d'arrêt possible au sixième |
| Risques | Trois risques peuvent faire dérailler le projet ; chacun a une parade et un responsable |
| Focus satisfaction client | Le NPS a perdu 12 points depuis la hausse des délais de livraison |
| Notre équipe | Une équipe qui a déjà déployé cet outil dans 4 groupes industriels |
| Budget | Nous vous demandons 1,8 M€ sur 18 mois, à décider avant le 15 décembre |
| Merci ! | Lancer le pilote en janvier : trois décisions à prendre aujourd'hui |
| Market overview | A $4B market growing 18% a year, led by mid-size firms |
| Key results | Churn halved after onboarding moved in-product |
| Unlock the power of AI for your team | Your analysts close the month in 3 days instead of 8 |
| Roadmap | Your team runs the model alone from month 3 |
| Why us? | We have run this migration 12 times; none overran by more than two weeks |

Each "after" assumes the user's material supplies the figure. If it does not,
keep the claim and write `XX` in place of the number.

## 11. Checks before delivery

- Every body slide has a message title with a verb, two lines at most on the
  render at a comfortable size (not shrunk by fitting), one claim.
- The titles alone tell the argument; the `summary` matches the titles.
- No title was truncated to fit a composition.
- Every figure has unit, period, source (or `XX`) and a reference point;
  points and percentages are not confused.
- French typography is applied: spaces, decimal comma, "€" after the number,
  accents on capitals, sentence case.
- Lists are parallel, 3 to 5 items, no list of one.
- Presented slides stay within the word budget; the speech is in the notes.
- No word from the table of tics survives without a reason.

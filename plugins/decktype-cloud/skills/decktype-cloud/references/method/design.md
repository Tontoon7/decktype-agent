# Design: registers, composition, images, data, from role to slide

Read this file after the playbook, before choosing compositions. It turns the
roles of [core.md](core.md) into slides that look deliberate, not generated.
Writing the words is in [writing.md](writing.md); rhythm, reveals and
transitions are in [dynamics.md](dynamics.md).

Sizes below are in Decktype points on the 1920 x 1080 canvas (48 such points
export as 24 pt in PowerPoint). Coordinates are `transform` values on that
canvas.

## 1. Choose a visual register first

A deck has one register. Pick it before the first composition, from the use,
the audience and the culture. **A chosen theme, gallery or trame wins**: apply
the method inside it and do not restyle the user's brand into another register.

| Register | Looks like | Use it for |
| --- | --- | --- |
| **Editorial-sober** | Generous white space, one accent, real photos used rarely and large, strong typography, charts with one highlighted series | Decision and board decks, consulting recommendations, French executive audiences, training slides |
| **Rich / showcase** | Veiled full-bleed photos on the highlights, alternating dark and light slides, figures staged very large, cards and numbers sitting on images | Keynotes, launches, sales openings, US audiences, investor demo days, any deck that shows what Decktype can do |
| **Data-dense instrument** | Fixed grid repeated every period, small multiples, tables, semantic colors, almost no images | Reporting, steering committees, pre-reads, appendices |

Defaults by audience, with their reason:

- **France**: editorial-sober, but never poor. A French executive reads
  overstatement as marketing; a light slide made of a plain list reads as
  unfinished. Sober means fewer elements, not weaker ones: one veiled photo
  per section, one large figure, a real chart.
- **United States**: rich. An image on every highlight, figures staged large,
  full slides. French sobriety can read there as a lack of means.
- **Non-technical audiences**: more images and staged figures, fewer tables.
- **Decktype showcase or demo decks**: always rich, and spectacular. They are
  the product's proof.

### What reads as flat, what reads as AI slop, what works

Practitioner taste, encoded as defaults; the user's request overrides it.

**Reads as flat.** A run of light slides each built on a plain list
composition (`content-text`, `checklist`, `roadmap`, `process`, `comparison` on
the light background): each one is correct, the sequence is bland. A plain
half-photo, half-text slide repeated: "very basic". Text pushed against the
edges or against an image with no margin: "too glued".

**Reads as AI slop.** A pile of big words, each with a thin rule and a
two-line description; an accent bar under every title; decorative numbering
`01 / 02 / 03`; monospaced eyebrows on every slide; a cream or default-blue
palette unrelated to the subject; three icon cards on every other slide;
stock photos of handshakes, puzzle pieces, glowing brains. Model vendors
themselves name these as the signature of generated slides. Prefer one strong
sentence on a veiled photo to six big words with descriptions.

**Works.**

- **A coherent photo set, reused by section**: three to five photos from the
  same shoot, light or provider, one per section, reappearing on that
  section's opening and closing slides. The deck looks art-directed.
- **Veiled full-bleed photo backgrounds**: the photo across the whole slide,
  a dark translucent rectangle over it (or the slide's `background_image`
  `overlay`), a white title, an eyebrow in a light tint of the accent, then
  cards or figures sitting on top.
- **Alternating dark and light slides**, so the rhythm is visible on the
  contact sheet. Never two dark full-frame statements in a row right after a
  dark cover: the opening then feels like a trailer with no content.
- **Cards and figures on images**, not beside them, when the image is the
  context of the figures.
- **Generous margins**: 120 points left and right, more around a statement.

## 2. Composition

### The grid

Use one grid for the whole deck, so that anything that moves means something.

| Zone | Value |
| --- | --- |
| Side margins | x = 120 to 1800 (content width 1680). Statements and covers: 160 or more |
| Top | Eyebrow at y = 96 (h 36), title from y = 144 |
| Title block | h 160 to 180: two lines at 60 to 64 |
| Body zone | y = 360 to 960 |
| Footer line (source, page) | y = 992, h 36, at 24 |
| Two columns | x = 120 and 1000, w 800 each (gutter 80) |
| Three columns | x = 120, 693, 1267, w 533 each (gutter 40) |
| Four columns | x = 120, 550, 980, 1410, w 390 each (gutter 40) |

`deck lint` flags elements within 3 % of an edge (about 58 by 32 points).
That is a technical floor, not a margin: practitioners leave 5 % or more, and
this grid leaves 6 to 9 %. Full-bleed images and decors are the exception;
declare them with `bleed` (`bleed.md` of the local `decktype` skill).

### Rules

- **One focal point per slide.** Before writing elements, name the one thing
  the eye must hit first (the figure, the photo, the sentence, the highlighted
  bar). Everything else is smaller, greyer or further away. Squint test: blur
  the slide in your head; what remains must be that thing.
- **Three levels of hierarchy at most**: title, body or evidence, note or
  source. A fourth level means a second slide or the speaker notes.
- **Alignment**: one left edge for title, body and source. Center only
  statements, covers and single figures. Align card tops and baselines; equal
  gutters.
- **White space groups better than lines and boxes** (Gestalt proximity).
  Separate groups with 60 to 80 points of space before adding a rule or a
  frame.
- **Reading order**: Z for sparse slides (title top left, focal point, then
  the call bottom right), F for dense ones (title, then scan down the left
  edge). Put the label of a figure where the eye arrives, not where it leaves.
- **Image and text**: the text sits on a calm zone or a veil, never on detail.
  A person in a photo should look toward the text, not off the slide.
- **Recurring elements never move**: title position, eyebrow style, source
  line, page number, logo. A shifting title between slides reads as a
  mistake.

## 3. Type sizes and legibility

`small_text` in `deck lint` fires below 12: that is the error floor, legible
from the first row only. It is never a quality target.

| Element | Presented (room or video call) | Read on screen | Video export |
| --- | --- | --- | --- |
| Statement, cover title | 80 to 120 | 72 to 96 | 90 or more |
| Slide title | 56 to 64 | 48 to 56 | 64 or more |
| Body, card text | **36 or more** (target); 28 is the premium floor for running text | 28 to 32 | **42 minimum** |
| Key figure | 160 to 280 | 120 to 200 | 200 or more |
| Eyebrow, labels, axis | 24 to 28 | 22 to 24 | 32 |
| Source, legal line | 24 minimum | 20 to 24 | 28 |

- **Size the room**: minimum size ≈ 11 x (distance to the last row ÷ image
  height). A 75-inch screen with the last seat at 5 m asks about 58; an
  auditorium about 90. Practitioner rules converge on the same range.
- **Video and hybrid**: 42 minimum, nothing in the corners (captures crop or
  overlay them), and the slide often shrinks to a thumbnail beside the
  speaker.
- **Read decks** may go smaller, but check them on a phone: a 16:9 slide in
  portrait shrinks to about a fifth.
- **Contrast**: 4.5:1 for text under 44, 3:1 above (the `deck check`
  thresholds). A projector raises the blacks: aim higher than the minimum.
  Dark backgrounds need medium or bold weights; light weights vanish.
- **Text on images** needs a veil or a calm zone. Neither `deck lint` nor
  `deck check` sees the photo: they compute contrast against shapes only.
  Judge the render.
- **Never lighten or shrink to silence lint.** Darken the ink, enlarge, or cut
  words. Never all caps beyond a few words, no long italics, two font
  families at most.

## 4. Color

Use the theme roles, never ad hoc hex values. `deck new` takes
`--background`, `--text`, `--accent`, `--surface`, `--muted`, `--positive`,
`--negative` and up to eight `--extra-color` entries.

| Role | Job |
| --- | --- |
| `background` / `text` | The reading pair; alternate them for dark and light slides |
| `accent` | **The one thing that matters** on the slide: the highlighted bar, the key figure, the active step. Signalling works only when signals are rare |
| `surface` | Cards, table headers, panels |
| `muted` | Context series, secondary text, rules, axes |
| `positive` / `negative` | Data semantics only: gain and loss, on target and off target |
| `extra` colors | A second brand color, or a stable category in charts |

- One accent per slide. Two saturated colors outside images is already a lot.
- Same entity, same color across the whole deck: "our product" is the accent
  everywhere, competitors stay muted.
- Never encode meaning by color alone (about 1 man in 12 has a color vision
  deficiency, mostly red and green): double it with a label, a position or a
  shape.
- No rainbow charts. Categorical colors only when categories really differ,
  and then from the theme palette.
- Light backgrounds read better on screens and lit rooms; dark backgrounds
  suit dark rooms and showcase decks. An all-white wall of slides in a dark
  auditorium dazzles.

## 5. Images

**An image earns its place** when it explains (a mechanism, a diagram), proves
(the product, the site, the team, the result) or sets a deliberate mood on a
`breath`, `section` or `cover`. A decorative image in a decision deck competes
with the argument; evidence shows seductive details hurt understanding most
when the pace is imposed, as in a talk.

**Sources, in order of preference:**

1. **The user's images**: product screenshots, team and site photos, logos
   (`deck image add`). A real photo beats any stock photo.
2. **Stock photos** through the elements bank (`deck elements list --kind photo`,
   then `add`), with the attribution shown when you propose them
   (`elements.md` of the local `decktype` skill). Search concrete nouns ("warehouse night",
   "chantier béton"), not concepts ("innovation").
3. **Generated images** through the cloud workflow
   (`cloud-image-generation.md` of the local `decktype` skill), for a set that
   must match exactly (same light, same palette) or a scene no stock shows.

**Fit the composition:**

| Composition | Image |
| --- | --- |
| `title-image`, `method-image`, `cta-image`, `checklist-image` | Portrait 4:5 or taller, or a cut-out portrait on transparent background; a landscape shows only its center |
| `image-full`, veiled backgrounds | Landscape 16:9, calm where the text and footer sit |
| `three-pillars` | Three images of the same family (same light, same distance) |
| `approach-arch` | A subject that survives an arch crop: centered, vertical |
| `case-study` | The client's context or result, never a generic office |

**Rules:**

- **One coherent set per deck**: same light, same color temperature, same
  distance to the subject. Mixing a warm lifestyle photo with a cold 3D render
  breaks the deck.
- **Cut-out portraits** (transparent PNG) on a colored field look designed;
  rectangular headshots of different origins look like a directory. A free
  `image` also accepts `mask: circle`.
- **Avoid clichés**: handshakes, puzzle pieces, glowing brains, lightbulbs,
  gears, people pointing at blank screens. They signal a deck without its own
  content.
- **Screenshots**: crop to the zone that matters and enlarge it; a raw full
  screen is illegible. Prefer a simplified version or two or three numbered
  markers to a busy capture. Remove personal data and browser chrome.
- **Veils**: black at alpha 110 to 170 (of 255) under white text; lighter
  veils for large titles, darker for body text. A gradient veil only behind
  the text zone keeps the rest of the photo alive.
- Rights: embed only images the user may use; credit Creative Commons or
  stock where the provider asks.

## 6. Data visualisation

**The title's verb picks the chart** (Zelazny): write the message first, then
the comparison it implies.

| Message | Chart | Avoid |
| --- | --- | --- |
| Items compared or ranked ("X leads", "three regions lag") | Horizontal bars sorted by value | Alphabetical order, pie |
| Change over time ("grew", "fell since") | Line (many points) or columns (few points), time left to right | Horizontal bars for time |
| Part of a whole ("two thirds come from") | Single stacked bar, or simple bars; pie only at 2 or 3 parts | Pie of 8 parts, several pies to compare |
| Gap to a target or budget | Positive and negative bars colored by sign | Two series side by side that force mental subtraction |
| Distribution | Histogram, scatter | An average alone |
| Correlation ("rises with") | Scatter with the key point annotated | Double vertical axis |
| Bridge between two values (margin, cash) | Waterfall (compose it from stacked bars) | A table of numbers |

**Make it say one thing:**

- **One highlighted series in the accent, the rest in `muted`.** Preattentive
  color is seen before reading.
- **Direct labels instead of legends**: write the series name at the end of
  its line as a free `text`, set `legend.visible` to false. The eye stops
  shuttling.
- **Start bars at zero** (`axis_y.min: 0`): a truncated axis exaggerates and
  break marks do not cancel the bias. Lines may zoom, and say so.
- **Two or three series maximum**; beyond, split or aggregate.
- **Annotate the point that matters**: a short sentence beside it, linked by a
  thin line ending exactly on the point.
- **Remove** gridlines you do not read, decimals you do not need, axis titles
  that state the obvious, borders, shadows, 3D.
- **Unit and period in the title or label**, the source in the footer line.
- **Table or chart?** A chart when the shape is the message; a table when the
  reader needs exact values or will look things up. For non-technical
  audiences, show a published chart with its source before any table.

**In Decktype:**

- `standard/graphique`: one series, categories up to 12, theme palette, unit
  through the `graphe` `value_labels` override (`suffix`). In a French deck,
  the binding carries `chart_labels` with `"decimal_separator": ","`.
- Free `chart`: multiple series, lines, stacked, horizontal, scatter, pie and
  donut. Set `color` per series from theme roles (accent for the message,
  muted for context), copy `colors.text` and `fonts.body` into `label_color`
  and `font_family`, set `value_labels` (`decimals`, `suffix`), and
  `axis_y` (`min`, `grid`). Fields: the cheatsheet's chart section; never
  invent one.
- **Big numbers**: `big-number` holds 5 characters ("1 000", "x3", "45 %"),
  `stats` 4. "1,8 M€" does not fit: move the unit into the label ("1,8" and
  "millions d'euros de revenus 2026"), use `case-study` (`result_value`, 10
  characters), or compose recipe K below. One big-number slide per section:
  ten of them no longer stand out.

## 7. Elements bank, icons, shapes

- **Icons only when they add recognition**: a recurring marker for a module,
  a channel, a persona. One family (Lucide), one size per slide (48 to 96),
  one stroke ratio, always with a label. Three generic icons over three cards
  add nothing.
- **Shapes and decors are structure, not ornament**: a panel that groups, a
  band that marks a section, a decor texture under a cover. Never an accent
  bar under every title.
- **Label a figure with precise thin lines** (`shape: line`, `from` and `to`,
  width 2 to 3, `muted` or text color) that end exactly on the target, rather
  than arrows. Add `marker_end` `dot` for a small landing point. Compute the
  target coordinates from the image or chart box, then verify on the render.
- **Arrows** (`line` with `marker_end: arrow`) only for flow or direction, never
  the filled `shape: arrow` pictogram to point.
- **Stickers and illustrations** belong to informal registers: training,
  workshops, internal kick-offs, social carousels. Not in a board deck.
- **Charts and tables from the bank** arrive with demo data: replace every
  value with the user's, or do not use them.

## 8. From role to slide

Message titles are often 60 to 110 characters. Most premium titles hold 40 to
64. When the message does not fit, choose a composition with a longer title
(`content-text` 114, `checklist-image` 116, `case-study` 106,
`content-two-cols` 102, `checklist` 95) or compose a free slide; never shorten
the message into a topic.

| Role | Premium composition(s) | `standard` fallback | Free recipe |
| --- | --- | --- | --- |
| `cover` | `title-image` (portrait); `image-full` (landscape) | `titre` | V |
| `thesis` | `statement`; `takeaway-list` with image | `statement` | V |
| `summary` | `takeaway-list`; `content-text` | `contenu` | S |
| `context` | `content-two-cols`; `approach-arch` | `contenu` | E |
| `shift` | `image-full`; `before-after`; `statement` | `statement` | V |
| `problem` | `big-number`; `takeaway-list`; `image-full` | `kpi`, `contenu` | K, V |
| `insight` | `statement-light`; `approach-arch` | `statement` | V |
| `solution` | `three-pillars`; `card-grid`; `loop`; `method-image` | `cartes` | V (cards on photo) |
| `demo` | `image-full` only for a full-screen product shot | none | D |
| `key-figure` | `big-number`; `stats`; `case-study` for long values | `kpi` | K |
| `chart` | none | `graphique` | C |
| `table` | none | `tableau` | T |
| `case` | `case-study` | `contenu` | E |
| `quote` | `quote`; `statement-light` (59 characters) | `citation` | Q |
| `comparison` | `comparison` (two options); `matrix-2x2` | `tableau` | M |
| `before-after` | `before-after` | `cartes` (two cards) | E |
| `process` | `process`; `loop`; `method-image`; `timeline` | `process` | E |
| `plan` | `roadmap`; `timeline` | `process`, `tableau` | T |
| `risks` | none | `tableau` | R |
| `team` | `three-pillars` (photos); `card-grid` | `cartes` | P |
| `ask` | `cta-image`; `statement` | `cloture` | A |
| `section` | `section-divider`; `image-full` | `statement` | V |
| `breath` | `image-full`; `statement` | `statement` | B |
| `exercise` | `checklist`; `statement` for the question | `contenu` | X |
| `closing` | `cta-image`; `takeaway-list`; `checklist` | `cloture` | Z |
| `appendix` | `content-two-cols`; `content-text` | `tableau`, `graphique` | T, C |

### Free recipes

Free elements: `text`, `shape` (rectangle, ellipse, line...), `image`, `icon`,
`chart`, `table`, `decor`, `video`. Skeletons are in the cheatsheet. Every
recipe shares the grid of section 2: eyebrow at (120, 96, 1680, 36) size 26
accent; message title at (120, 144, 1680, 176) size 60, display, bold; source
at (120, 992, 1680, 36) size 24 muted. Colors come from theme roles.

**V. Veiled photo statement (cover, thesis, shift, section, cards on photo).**
Slide `background_image` with `fit: cover` and an `overlay` of black at alpha
130 to 160, or a full-bleed `image` (0, 0, 1920, 1080, `bleed: true`) under a
rectangle (0, 0, 1920, 1080) in black at alpha 140. Eyebrow at (160, 300) in a
light tint of the accent; sentence at (160, 350, 1300, 360) size 80 to 96,
white, bold, at most 15 words. For cards on the photo: three rectangles at
y = 640, w 533, h 280, fill white at alpha 230 or surface, `corner_radius` 16;
inside, a figure or label at size 44 bold and one line at 28.

**S. Summary with a message title.** Title (the answer). Three support rows
at y = 400, 560, 720, each: a lead at (120, y, 620, 120) size 40 bold, and the
explanation at (800, y, 1000, 120) size 32. A thin `muted` line between rows
at x 120 to 1800 only if space alone does not separate them. Accent on the
one lead that carries the decision.

**E. Assertion and evidence (context, case, process detail).** Title, then
one evidence block in the body zone: a diagram, image or chart at
(120, 360, 1100, 600) and two or three labels at (1300, ...) w 500 size 32,
each linked to its target by a thin line.

**K. Key figure with a long value.** Number at (120, 280, 1680, 300) size 200
to 260, display bold, accent ("1,8 M€", "20 000 / jour"); label at
(120, 600, 1680, 70) size 48 bold; comparison point at (120, 690, 1400, 100)
size 32 ("contre 1,1 M€ en 2025"); source in the footer line. On a veiled
photo for the showcase register.

**C. Chart with a message title and an annotation.** Title states what the
data shows. Free `chart` at (120, 330, 1300, 620): one accent series, others
`muted`, `legend.visible` false, `axis_y.min` 0, `value_labels` off when
they clutter (write the one value that matters as a free text). Annotation column at (1480, 360, 320):
the key value size 72 bold accent, two lines size 28 explaining it, and a
thin line from the annotation to the data point. Series names as free texts
at the end of each line. Source and period in the footer line.

**T. Table.** Title, then a free `table` at (120, 330, 1680, up to 600):
`font_size` 28 presented (22 to 24 read), `cell_padding` 16, `header_fill`
surface, thin `muted` border, numbers right-aligned, the row that matters
with `fill` surface and `emphasis`. Seven rows at most when presented; more
go to the appendix.

**R. Risk register.** Title ("Trois risques, tous couverts avant mars").
Table at (120, 330, 1680, 560), columns Risk / Likelihood / Impact /
Mitigation and owner, weights 3, 1, 1, 4. Likelihood in words or natural
frequencies ("1 sur 5"), never color alone; `negative` ink only on the high
level. Three to six risks.

**M. Options against criteria.** Title gives the recommendation. Table at
(120, 330, 1680, 560): criteria as rows (four to six), options as columns
(three or four, status quo included), cells in short words ("Oui",
"Partiel", "12 mois"), not checkmarks alone. The recommended column has its
header `fill` in the accent with background-colored ink, other headers
surface. A bottom line at (120, 920) size 28 states the trade-off.

**D. Demo or screenshot.** Screenshot cropped to the zone that matters at
(120, 300, 1180, 664) over a surface rectangle 16 points larger with a soft
`shadow`. Two or three numbered markers (ellipse 56, accent, number size 28)
placed on the target; matching explanations at (1380, ...) w 420 size 32.

**Q. Quote with a face.** Cut-out portrait at (1240, 180, 560, 900) on a
surface field; quote at (120, 300, 1000, 420) size 52; author size 32 bold,
role size 26 muted below.

**P. Team.** Three or four cut-out portraits with `mask: circle`, 280 points,
on the column grid at y = 360; name size 36 bold, one line of credibility for
this project size 28. No logo wall of past employers.

**A. Ask.** Dark slide. Eyebrow "Décision demandée" / "Our ask". The ask
sentence at (120, 240, 1500, 260) size 72 bold: what, how much, by when.
Three facts at y = 620 on the three-column grid: value size 56 bold accent
("450 k€", "15 janvier", "18 mois"), label size 28. Next step if yes at
(120, 900) size 32.

**X. Exercise.** Eyebrow "À vous" / "Your turn", fixed for every exercise of
the deck. Instruction at (120, 200, 1000, 400) size 56: a verb, a task, an
output. Surface panel at (1240, 300, 560, 520): duration size 120 bold accent
("10 min"), format size 32 ("en binôme"), deliverable size 28.

**Z. Closing without image.** Dark slide. Message at (120, 200, 1500, 280)
size 72: the decision or the takeaway. Two or three next steps or takeaways
on the three-column grid at y = 620: number or date size 44 accent, text
size 32. Contact line at (120, 980) size 26. Never "Merci" alone.

**B. Breath without text.** Full-bleed image only (`image-full` requires a
title). Slide `background_image` with no overlay, or an `image` at
(0, 0, 1920, 1080) with `bleed: true`. Optional caption at (120, 980) size 26
on a veiled band.

## 9. Variety without chaos

- **Vary compositions with the content type**: a new kind of content gets a
  new composition, the same kind keeps the same one. Never the same template
  three times in a row (`repeated_template` flags it), except in reporting,
  where a stable format is the point and the reader builds a sense of normal.
- **Mix densities**: after two dense slides, a light one (a figure, a
  statement, a photo).
- **Keep the system stable**: same title position and size, same margins,
  same eyebrow style, same source line, same chart styling, same veil
  strength. Variety lives in the body zone, never in the frame.
- **Alternate backgrounds deliberately**: light for evidence, dark or veiled
  photo for openings, statements and the ask. Plan the sequence on the
  outline, then check it on the contact sheet: it should show a pattern, not
  noise.
- **Do not overuse the house motifs**: eyebrows, thin rules and oversized
  indexes become a generated look when every slide carries them. Drop the
  eyebrow where the title already says enough.

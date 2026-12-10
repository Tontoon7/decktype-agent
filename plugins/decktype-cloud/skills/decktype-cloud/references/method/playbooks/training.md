# Playbook: training and teaching decks

Read [core.md](../core.md) first. This playbook adds what is specific to decks
whose success is measured by what learners can do after the session, not by
what they thought of it.

## 1. When to use, and when not

Use it for a training session (in-room or virtual class), a workshop where
participants produce something, a course, an onboarding sequence, a teaching
webinar, and the take-away handout that goes with any of them.

Do not use it for:

- a talk meant to inspire or change minds, with no practice: [keynote.md](keynote.md);
- a product demo meant to sell: [sales.md](sales.md);
- an internal briefing that asks for a decision: [decision.md](decision.md);
- a status update on a training programme (attendance, budget): [reporting.md](reporting.md).

If learners are asked to do something, design it as a training deck even
when the user calls it "a presentation".

## 2. What the audience must be able to do after it

Perform a task of their job (a procedure, a tool, a judgement call, a
conversation) to a stated criterion, and keep doing it a month later. Not
"know about" or "be aware of".

The design unit is therefore **the learner's activity, not the slide**. The
deck triggers, frames and corrects that activity. Lecture alone is the weakest
format: active learning raises scores by about half a standard deviation and
cuts failure rates by about a third (Freeman, 225 studies).

## 3. The family of decks

A training produces up to three objects from one source. Never let one file
do two jobs: it ends too dense for the room or too empty for rereading.

| Object | Mode | Content |
| --- | --- | --- |
| Projected deck | Presented | Assertion-evidence, light text, detailed speaker notes; alert above 30 slides per hour of talk |
| Take-away handout | Read | Same message titles and visuals, plus the explanation from the notes, answer keys, long procedures, references |
| Job aid | Read, at the workstation | One page: the procedure or criteria to keep next to the keyboard |

Typical volumes by variant:

| Variant | Duration | Projected slides |
| --- | --- | --- |
| In-room session | Half-day (3 h) | 30 to 45 |
| Virtual class | 60 to 90 min modules | 20 to 40 per module |
| Workshop | 2 h to 1 day | 10 to 25, mostly instructions |
| Course | 1 h 30 to 3 h | 25 to 60 |
| Onboarding | 30 to 90 min sequences over weeks | 15 to 30, plus a read version |
| Webinar | 45 to 60 min, replayed | 25 to 45 |

Size the deck by real talk time, not by available content.

**Handout timing.** Hand out a gapped version (titles, key terms, blanks) at
the start and the complete version only after the retrieval moments, so the
answers are not given before learners search for them. Build the handout as
a second deck in read mode or with `deck new <file> --format a4`; use
`a4/one-pager` for the job aid only when two to four figures fit (its `stats`
slot is required). In France the handout is also a Qualiopi compliance item.

## 4. Arcs

### Arc A: the session (default for training, course, virtual class)

Opening, then a module loop repeated about three times, then a retrieval
close.

**Opening (first ten minutes)**

| Role | Content | Composition |
| --- | --- | --- |
| `cover` | The capability as title ("Chiffrer un devis juste du premier coup"), not the theme; date, trainer | `title-image` with the photo of the first section; `standard/titre` without a photo |
| `problem` | A real failed case from their job (a rejected quote, a screen, a figure) and an open question | `image-full` with the document or photo, title as a question; `statement` without an image |
| `exercise` (pre-questions) | 2 to 4 questions on exactly the key ideas to come, answers not given; learners write or vote | `checklist` (one question per item, 64 chars) |
| `summary` (objectives) | 3 to 5 observable objectives: action verb, condition, criterion | `checklist` (`text` = objective, `detail` = criterion) |
| `plan` (path) | Modules phrased as capabilities, times, breaks, on one slide | `timeline` (`date` = time); `standard/process` |
| `context` (pre-training) | The 3 to 6 terms or parts named before they are explained, labelled visual | `approach-arch` for one term; `card-grid` for 2 to 4 |

**Module loop (repeat; 45 to 60 min each in room)**

| Role | Content | Composition |
| --- | --- | --- |
| `section` | Number, capability, the question the module answers | Free veiled-photo slide (recipe in section 8); `section-divider` (`subtitle` = question) |
| `exercise` (spaced recall, from module 2) | 1 to 3 questions on an earlier module, not always the previous one; the answer on the next slide | `statement` (the question), then `takeaway-list` (the answer) |
| `insight` / `chart` / `demo` (concept, 1 to 4 slides) | Assertion title of two lines max, one visual proof (diagram, annotated screenshot, chart), 25 words max outside the title | `image-full`, free composition, `standard/graphique`, `loop`, `matrix-2x2`, `big-number` |
| `case` (their job) | Right after the concept: the idea applied to their documents, screens, numbers | `content-two-cols`, `case-study` when there is a quantified result |
| `process` (worked example) | Numbered steps with the reasoning of each | `process` (2 to 5 steps); `method-image` (2 to 4 steps plus an image) |
| `comparison` (contrast) | A success and a failure side by side, same request: "what changes?" | `comparison`; `before-after` |
| `exercise` | Goal, steps, end time, format, deliverable, success criterion, what to do when done | Recipe in section 8 |
| `comparison` / `summary` (debrief) | Frequent errors, correction, criterion restated | `comparison` (expected vs observed); `takeaway-list` |

**Close (last 20 to 30 minutes, no new content)**

| Role | Content | Composition |
| --- | --- | --- |
| `exercise` (free recall) | "Three minutes, one sheet, no notes: everything you remember" | `statement` |
| `summary` (revealed synthesis) | The module assertions, in the order of the objectives | `checklist` (up to 5); `takeaway-list` (2 or 3) |
| `exercise` (self-check) | The opening objectives, as self-assessment | `checklist`, same items as the objectives slide |
| `plan` (follow-up) | Spaced reminders at D+2, D+7, D+30, resources, job aid | `timeline` |
| `closing` | See section 10 | `standard/cloture`; `cta-image` |

### Arc B: the workshop

The deck is a dashboard. Prefer it when participants leave with a deliverable
they made.

`cover` → `problem` → `summary` (the deliverable they will produce, shown as a
finished example) → `context` (the canvas or method, one slide) → then per
activity: `exercise` (instruction slide, left on screen for the whole activity)
→ `breath` (break, with return time) → `exercise` (gallery or pitch of
productions) → `summary` built from their productions, not prepared in
advance → `plan` (who does what next) → `closing`.

### Arc C: webinar and onboarding

Webinar: `cover` with a concrete promise → `exercise` (pre-question poll in
the first three minutes) → `context` → alternate `demo` and `exercise` (a
content question every 5 to 6 minutes) → `exercise` (final retrieval poll) →
`closing`. Chapter the replay.

Onboarding: spread over several weeks (compliance, role, culture, people). A
`team` slide "who to ask for what" beats an org chart. Always produce a read
version: a non-trainer manager will present it, or nobody will.

## 5. Must carry, evidence expected

Must carry: observable objectives (taken back at the end), pre-questions,
a fully specified `exercise` per module, spaced recall from module 2, free
recall before the synthesis, an "if..., then I..." action plan with a first
dated application, and speaker notes usable by someone who did not write the
deck.

Evidence expected: the learners' own cases, documents, screenshots, error
patterns and numbers, the main quality lever. When missing, leave `XX` and a
placeholder labelled "screenshot of your quote tool" rather than a generic
example, and list them at delivery. Every statistic carries its source. Never
show a learning myth (learning styles, the learning pyramid, "70 % forgotten
in 24 hours", "10 % of training transfers", the 10-minute or 8-second
attention span), not even in a train-the-trainer deck without the real study
beside it.

## 6. Density by mode

| Slide type | Projected | Read (handout) |
| --- | --- | --- |
| Concept | 25 words max outside the title, alert above 40; one visual proof | Full sentences, the explanation from the notes |
| List | 4 items max, 2 lines max each | 6 items, full sentences |
| Exercise instruction | Up to 60 words: it is read without the trainer | Same, plus the answer key on the next page |
| Second-language audience | More text on screen (key terms, figures, titles), slower pace, a glossary | Same |

Body text at least 36 px on a 1920 frame in a room, larger for a shared
video window; titles at least 56 px.

Reading a paragraph aloud while a diagram waits hurts; a few keywords echoing
the speech do not (the redundancy effect is weak in recent counts, median d
about 0.10, and reverses for second-language audiences). Long procedures go
into the handout, not into speech.

## 7. Titles

| Slide | Form | Example FR | Example EN |
| --- | --- | --- | --- |
| Concept | Assertion, full sentence, two lines max even when the budget allows four | « La marge se perd surtout dans les reprises non facturées » | "Margin leaks mostly through unbilled rework" |
| Exercise | Imperative or question, with end time | « À vous, par deux : classez ces cinq demandes (fin à 10 h 45) » | "In pairs: sort these five requests (end 10:45)" |
| Section / path | A capability, not a theme | « Estimer la charge sans se tromper » | "Estimate the workload right" |
| Recall | The question itself | « Sans vos notes : quelles sont les trois sources d'écart ? » | "No notes: what are the three sources of variance?" |
| Contrast | The question that makes the principle emerge | « Même demande, deux réponses : qu'est-ce qui change ? » | "Same request, two answers: what changes?" |
| Cover | The capability promised | « Répondre à un client mécontent en trois temps » | "Handle an unhappy customer in three moves" |

A long assertion overflows most premium titles: use `content-text` (114),
`content-two-cols` (102), `checklist` (95), `checklist-image` (116) or a free
slide; never cut it back into a topic. Address learners directly
(conversational style helps transfer), with the formal "vous" in French unless
the organization uses the informal form. No English calques in French decks
("Takeaways", "Wrap-up"), no childish touches.

## 8. Design register

**Rich, not flat.** Repeated light slides on a plain list template read as
bland and tire the room. Default register:

- **A coherent photo set reused by section.** Pick one photo per module (stock
  via `deck elements list --kind photo --query "<words>"`, or the user's own: their workshop,
  their tools, their site) and reuse it on that module's `section`, its
  `exercise` and its `takeaway-list` backdrop. Learners orient themselves by
  the image.
- **Veiled photo backgrounds** for section, problem, exercise and breath
  slides: the photo full-bleed, a dark translucent rectangle over it (opacity
  about 0.55 to 0.7), white title, eyebrow in a light accent, then cards or
  figures on top. One strong sentence on a veiled photo beats a pile of big
  words with thin rules.
- **Alternate dark and light.** Concept slides with diagrams and screenshots
  sit on light backgrounds; the veiled slides give the dark beats. Never two
  dark full-frame statements in a row right after a dark cover.
- Keep generous margins: text glued to a card edge reads as unfinished.

**Images that teach.** On concept slides, an image shows the real object, a
relation, data, a change or a cause. A spectacular photo next to a useful
diagram hurts (seductive details). Labels go on the parts of the diagram (spatial
contiguity), linked by precise thin lines that end exactly on the target, not
arrows. Screenshots: crop to the action zone, enlarge, number the marks in
step order, one action per screenshot, before and after states.

**Data for non-technical learners.** Show a published chart with its source
(institution, year) before any table, which comes after or in the handout.
Charts via `standard/graphique` or a
free `chart`; tables via `standard/tableau` or a free `table`.

**Cut what does not land in session.** For non-technical learners, drop the
long end-to-end demo chain section (tool A feeds B feeds C, step by step) and
the "rules that protect us" section (GDPR, compliance): neither holds the
room. Fold the one rule that matters into the exercise where it applies ("check
that no client name is in the prompt") and put the rest in the handout.

**Exercise slide recipe.** No premium composition exists for it; compose it.

Free slide (preferred):
1. Background: the module's photo full-bleed, dark veil rectangle.
2. Eyebrow (light accent): "Exercice 2 · par deux" / "Exercise 2 · in pairs".
3. Title (white, imperative): the task and the end time, "Classez ces cinq
   demandes clients (fin à 10 h 45)".
4. Left column, 2 to 4 numbered steps, one line each.
5. Right, a light card with labelled lines: **Durée** 15 min, fin à 10 h 45;
   **Livrable**: what they hand in or show (a sorted list, a filled canvas);
   **Réussi si**: the criterion; **Fini avant ?**: the extension task
   ("ajoutez un sixième cas piège" / "add a sixth tricky case"); **Aide**: where
   (the handout page, the trainer).
6. A last line: "Les erreurs sont attendues : c'est là qu'on apprend" /
   "Mistakes are expected: that is where learning happens".
Total 40 to 60 words, body at 36 px minimum.

Fallback: `checklist` with the title as instruction and end time (95 chars),
items as steps, and `detail` carrying deliverable, criterion and
when-done task; or `checklist-image` with a photo of the material they work on.

Register by audience follows [core.md](../core.md): sober but never poor in
France, maximalist in the US.

## 9. Dynamics

- **Module rhythm in room (45 to 60 min):** 5 min recall, 10 to 15 min talk, 5
  min worked example, 15 to 20 min practice, 5 to 10 min debrief. Never more
  than 15 to 20 minutes of continuous talk without a question or activity.
- **Virtual:** a content interaction about every 5 minutes. In a video
  lecture, short quizzes about every 5.5 minutes halved mind-wandering, 41 %
  to 19 % (Szpunar, one lecture). Place each `exercise` by cumulative time,
  not by slide count: add up the planned minutes in the notes and insert one
  when the total since the last interaction reaches about 5 minutes. At the
  default of 2 minutes per content slide, that is after every two or three
  content slides.
- **Replay:** segments under 6 minutes; median engagement caps there (Guo, edX).
- **Half-day:** three modules, a 15-minute break around 1 h 15 to 1 h 30, last
  20 minutes for retrieval and action plan. **Full day:** four blocks of about
  1 h 30; open the afternoon with a recall of the morning.
- `section` at each module start; `breath` slide for breaks, with the return
  time written large.
- **Reveals:** duplicate the slide (the question, then question plus answer).
  If `deck capabilities --json` advertises transitions, use a plain one there
  and no decorative ones elsewhere; animation helps only when the change
  itself is what must be learned.
- **Speaker notes** carry the explanation, timing ("10:30, 12 min"), the
  question to ask and expected answers, errors to watch during the exercise,
  the answer key, the transition sentence. Never the slide text again.

## 10. Closing slide

Questions and answers come before it. The last slide, left on screen, carries:

- the first application: "Lundi : si [situation], alors je [action]" /
  "Monday: if..., then I...", with a date;
- the follow-up: reminders at D+2, D+7, D+30 and the job aid;
- the feedback link or QR code with a usefulness question ("What will you
  apply, and when?"), not "Did you enjoy it?";
- a contact line.

Never "Merci", "Questions ?" or a recap read by the trainer. Use
`standard/cloture` (`message` = the action, `etapes` = the follow-ups); place a
QR code as a separate image element (the `cta-image` image is cropped).
Onboarding closes on "who to contact for what" and the next step.

## 11. Non-obvious moves

1. **Aim pre-questions at the three key ideas only.** The benefit holds on
   the questioned content (g about 0.54), near zero elsewhere, and grows when
   learners commit to an answer (St. Hilaire).
2. **Replace the recap slide by a question slide, then reveal the synthesis.**
   Rereading wins at five minutes, testing wins at one week: 61 % against 40 %
   (Roediger and Karpicke).
3. **Open each module with a question on an earlier module, not always the
   last one.** One slide gives both retrieval and spacing, the two most robust
   effects in learning research.
4. **Show two cases side by side and ask what they have in common.** Comparing
   cases makes the transferable principle emerge; studying the same cases
   separately does little (Gentner and colleagues).
5. **Show the counter-model for judgement skills** (customer relations,
   management), never for a procedure with a single right way (Taylor,
   behaviour modelling).
6. **Write "mistakes are expected" on the instruction.** Error-encouraging
   practice transfers better, especially to tasks unlike the training ones
   (Keith and Frese).
7. **Tie an example to their job right after each concept.** Their document,
   screen or number is what transfers; the generic example signals a weak deck.
8. **Fade worked examples:** one complete, one missing the last step, then an
   autonomous exercise. Skip quickly to practice for experts, who are slowed
   by full guidance (expertise reversal).
9. **Interleave look-alike cases** in exercises (two request types easy to
   confuse) rather than practising them in blocks (Brunmair and Richter).
10. **Announce that the activities will feel less productive than a lecture,
    and why.** Fluent passive sessions are rated higher and teach less
    (Deslauriers); naming it prevents the rejection.
11. **Propose two half-days a week apart instead of one full day** when the
    client wants retention at a month; spacing beats massing at equal time
    (Cepeda). Say it at framing, not after the deck is built.
12. **Show the end time, not a duration,** on the instruction left on screen
    during the exercise.
13. **Ask for the learners' typical errors.** They feed contrasts, quiz
    distractors and debriefs; quizzes test application between close cases,
    not definitions.
14. **Involve the manager:** add "send your plan to your manager" to the
    action plan; transfer depends on the work environment (Blume).

## 12. Typical failures and the fix

| Failure | Fix |
| --- | --- |
| Topic title plus six bullets ("Le chiffrage") | Assertion title and a visual proof: in an 8-minute talk, assertion-evidence slides gave better comprehension and fewer misconceptions (d = 0.47) (Garner and Alley) |
| 80 % lecture, exercises cut for lack of time | An `exercise` per module, timed in the notes; cut content, not practice |
| Objectives "comprendre", "être sensibilisé"; a theme agenda | Observable objectives; a path of capabilities with times |
| Exercise "Réfléchissez en groupe" with no parameters | Full recipe: duration, format, deliverable, criterion, when-done task |
| Every slide a title and 3 to 5 equal bullets, light background | Veiled photo sections, diagrams, contrasts; vary compositions (lint `repeated_template`) |
| The slide PDF sent as "the handout" | A separate read-mode handout and a one-page job aid |
| One quiz at the end of the day, last slide "Merci" | Recall per module, free recall before the synthesis, action-plan closing |
| Notes empty or identical to the slide | Explanation, timing, expected answers, errors to watch |

## 13. Checks before delivery

- Objectives slide within the first six, with action verbs; the same
  objectives reappear in the close.
- A pre-question slide before the first concept slide.
- Each module: a `section`, and from module 2 a recall question in its first
  three slides.
- Cumulated talk between two `exercise` slides: 15 to 20 min max in room,
  about 5 min remote, 6 min per replay segment (use `estimated_seconds` in
  the outline, else 2 min per slide).
- Every `exercise` slide states end time, format, deliverable and when-done task.
- Concept slides: two rendered title lines max, 25 words max outside the title.
- Free recall before the synthesis; action plan in the last four slides.
- Photo set consistent by section; no two dark full-frame statements in a row;
  no decorative image on a concept slide.
- No myth; every figure sourced.
- Notes on 80 % of content slides if someone else presents.
- Handout and job aid produced, or listed as next step in the delivery
  message with the `XX` cases to supply.

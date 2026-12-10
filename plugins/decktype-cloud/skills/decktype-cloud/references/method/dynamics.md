# Dynamics: rhythm, reveals, transitions, media and live delivery

Read this file once the outline exists, before writing speaker notes. A deck
is watched in time: its rhythm decides whether the room follows. Structure is
in [storytelling.md](storytelling.md), compositions in [design.md](design.md),
the use-specific timing in each playbook.

## 1. Rhythm and pacing

### Slides per minute

Time each slide by what the audience must do with it, not by a fixed rate.

| Use | Pace | Reason |
| --- | --- | --- |
| Decision, committee, board | About 2 min per presented slide; present at most a quarter of the slot, the rest is discussion | The session exists to decide; 40 slides for 20 minutes turn it into a lecture |
| Sales presentation, tender defense | 1.5 to 2 min per slide; at most 1 slide per 2 min in a defense | The buyer must talk; winning demos avoid long monologues |
| Investor pitch, presented | About 2 min per slide (ten slides for twenty minutes); demo day 5 to 7 slides for 2 to 3 min | Leaves time for questions, where the partners decide |
| Training | About 2 min per content slide, broken by activities | Learning happens in the activities, not the slides |
| Keynote, talk | 20 to 40 s per slide, image-heavy | One idea per slide, many slides; the speaker carries the text |
| Constrained formats | Pecha Kucha 20 slides x 20 s; Ignite 20 x 15 s | Imposed; the form forces the cut |

Two alarms on any presented deck: a slide planned under 10 s outside a fast
format (nobody reads it), or over 3 min (a static slide while the speaker
talks about something else). Split or merge. If the outline supports
`estimated_seconds`, fill it and check the sum against the slot minus
questions.

Reading speed sets the floor: French readers read about 214 words per minute
silently and 180 aloud. A 40-word slide takes 11 to 13 seconds to read. After
showing a dense slide, the speaker stays silent two or three seconds and lets
the room read, then adds what is not on screen.

### Alternate dense and light

A deck where every slide has the same weight hides its structure. Plan a
light slide (statement, key figure, photo, question) after every two or three
dense ones, and place the strongest light slide where attention dips: after
the first third, and just before the ask. The data shows short lapses that
come back in shorter cycles as a talk goes on; a change of mode (question,
demo, change of slide type) restarts attention. There is no 10-minute rule.

### Where `section` and `breath` go

- `section` opens each part of a deck over about fifteen slides, or of any
  talk longer than 20 minutes. It announces where we are and what this part
  proves. Short decks skip it: the summary already does the job.
- `breath` goes before a shift of tone (from problem to solution), after a
  heavy evidence sequence, and before the ask. One per 8 to 12 slides at most;
  a breath that interrupts nothing is padding.
- Never two dark full-frame statements in a row right after a dark cover:
  the opening feels like a trailer. Alternate with a light evidence slide.

### The tension curve

A talk that moves people oscillates between **what is** (today's cost, the
problem, the objection) and **what could be** (the new state, the result),
each return widening the gap, until the ask resolves it. Practical use:

- Write the outline, then tag each slide `is` or `could be`. A deck that is
  all `could be` informs and moves nobody; it lacks a frank description of
  the problem and an objection handled.
- Plan one moment people will retell the next day (a live demo, a figure in
  human scale, a person's story, a before-and-after on the same image) in
  the middle third, not at the end.
- Put the main message in the first and last minute; it is what the room
  keeps best.
- Bring the central idea back three times in three forms (sentence, figure,
  image), always with the same words for a priority.

## 2. Reveals and progressive disclosure

Builds and animations inside a slide are not in the format. Emulate a reveal
with **consecutive slides that add one element each**: same composition, same
positions, only the new element appears. The audience sees a build.

**When to do it.** A complex diagram built in two or three steps synchronized
with speech (segmenting helps novices); a chart where the axes come first,
then the reference series, then the surprising one; a list of options
discussed one at a time; a before-and-after on the same frame; a product
reveal where the screen stays bare until the room reacts.

**When not to.** Read decks and PDFs (the reader sees three near-identical
pages: keep only the final state); a simple slide (animating it adds noise);
more than four steps (the room loses the whole).

**How in Decktype.**

1. Build the final slide first and check it.
2. Duplicate it once per step, with fresh slide and element ULIDs.
3. On a free slide, delete from each earlier copy the elements not yet
   revealed. On a bound slide, never change the list length (the template
   reflows and positions jump): hide the elements not yet revealed with an
   `opacity` override at 0 on their `template_key`, so every position stays
   identical. Through the cloud connector, overrides are not available: a
   reveal is then only consecutive slides of the same template with the
   list slots progressively filled, and positions may shift as the list
   grows. In that channel, prefer no reveal when the render shows a jump.
4. Grey the elements already discussed (`muted` color) while the new one
   carries the accent: the eye goes to what is new.
5. Render the sequence and compare the copies: nothing may move by a single
   point.
6. For a deck that is both presented and sent, deliver the reveal in the
   presented version and the final state alone in the read version, or tell
   the user which slides to remove before sending.

## 3. Transitions between slides

Slide transitions are not in the format today. Use them **only if
`deck capabilities --json` advertises transitions**, and then only with the
fields it documents; never write an unadvertised field.

When they exist, restraint is the method. Decorative transitions add
nothing; motion helps only when the change itself carries meaning.

| Transition | When |
| --- | --- |
| None, or a short fade | The default between all slides |
| Push | A sequence that advances in one direction: process steps, timeline, chapters |
| Zoom | Drilling down from an overview into one part, and back out |
| Motion between shared elements (the planned "Legato" family) | Only where two consecutive slides share something: figures becoming cards, cards becoming bars, a photo moving from full bleed to a frame |

- One family per deck. A different transition on each slide is the
  signature of an amateur deck.
- No transitions in a demo day, a defense or a constrained format; no
  flashing ever.
- A reveal sequence (section 2) takes no transition between its steps, or the
  shortest fade: the build must look like one slide.

## 4. Video and media

- **Insert** with `deck media add <deck> clip.mp4 --slide N --poster poster.png`
  (MP4, a poster is required). The app plays videos while presenting; PNG,
  PDF and the `deck video` export show the poster. Choose a poster that works
  as a still: it is the version every reader sees.
- **Ambiance loops**: `--autoplay --loop --muted`, 5 to 15 seconds, behind a
  `cover`, a `section` or a `breath`. Veil them like a photo if text sits on
  top.
- **Demonstration clips**: short, 30 to 90 seconds, one action each, sound
  only if it matters. A long demo belongs in the live product, not in a
  slide. Never autoplay with sound.
- **Size**: up to 50 MB embedded; beyond, the video stays linked and must
  travel with the deck to the presenting machine. Do not promise playback in
  PowerPoint for Mac or Keynote before a real check.
- **Export to video** (`deck video`, `--seconds` 5, 10, 15 or 30 per slide):
  every slide gets the same duration, so plan one idea per slide, text 42 or
  more, nothing in the corners. Choose 5 or 10 seconds for a fast social
  sequence, 15 for slides with a sentence to read.
- **LinkedIn carousel**: export the PDF (`deck pdf`). Slides may have their own
  size: a 1080 x 1350 portrait page reads far better on a phone than 16:9.
  First page = the promise, last page = the takeaway or the action.

## 5. Live delivery support

### Speaker notes

Every presented slide gets `notes`. Notes are where the explanation goes once
the slide keeps only the assertion and the evidence; they are also the read
version for a colleague who presents the deck. Write, in this order:

1. **The sentence to say** when the slide appears: the message in spoken
   words, not the title read aloud.
2. **Two or three points** to develop, with the figures and their source
   ("Source : rapport annuel 2025, p. 14").
3. **The transition sentence** to the next slide ("Ce coût a une cause : ...").
4. **A timing mark** ("2 min ; à 12 min on doit être ici").
5. **Anticipated questions** with their short answer, and the appendix slide
   that answers them ("Si on demande le détail par région : annexe A3").

Notes never repeat the slide text word for word. In a training deck that
someone else will deliver, annotate at least four slides out of five,
including the instructions and timing of each exercise. Story outline
preparation notes are private and do not become speaker notes: write `notes`
explicitly.

### Timing per section

Give each section a time budget and write the cumulative time in the notes of
its first slide ("Partie 2, 8 min, fin à 18 min"). Leave a buffer: plan for
80 % of the slot when questions are expected. Know in advance which slides to
skip if time runs short, and say so in the notes ("Si retard : passer
directement à la slide 14").

### Appendix and Q&A

- Put appendix slides **after the closing slide**, one per foreseeable
  question or objection. Any question asked twice in rehearsals or previous
  meetings deserves a reserve slide.
- Give appendix slides descriptive titles and numbers (A1, A2...) so the
  speaker can jump to them and the reader can find them.
- Number slides in any deck that is sent or presented by video call, so
  people can say "slide 12".

### The closing slide stays on screen

The `closing` slide stays up during questions and while people leave, often
longer than any other slide. It carries the takeaways, the decision or the
next step, and a contact line; never only "Merci" or "Questions ?". When a
discussion starts, a deliberately neutral or dark slide brings eyes back to
the speaker; return to the closing slide for the end.

## 6. Interaction moments

People who answer, vote or act remember and transfer more than people who
watch. Plan interactions in the outline, not on the day.

| Setting | Cadence |
| --- | --- |
| Training in person | An activity every 15 to 20 min of exposition at most |
| Video call, webinar | A question, poll or chat prompt about every 5 min (short tests every 5 or 6 min halved mind-wandering in a recorded lecture) |
| Talk, keynote | A rhetorical question in the opening only for an audience that needs hooking; a show of hands mid-talk |
| Decision meeting | Stop presenting after the summary and the options; the discussion is the interaction |

**How the deck signals them.**

- An `exercise` slide has a fixed look for the whole deck (same eyebrow
  "À vous" / "Your turn", same panel, same position of duration and output),
  so the room recognizes the mode at a glance.
- A question to the room is a `statement` slide holding only the question,
  then a second slide with the answer or the poll result: a two-slide reveal.
- Pre-questions on the key ideas at the opening of a training prime what to
  look for; answer them at the end.
- A poll result is a `chart` with the answer that matters highlighted, built
  live or added after the session.
- In training, prefer active recall before the closing (the audience writes
  the three takeaways, then compares with the synthesis slide) to a projected
  recap; the closing slide itself carries the first application (see
  [training.md](playbooks/training.md)).

## 7. Final rehearsal

Run it once the deck is final, not on a draft: rehearsal is where timing,
reveals and the demo fail, and where the titles prove they carry the story.

1. **Timed run-through with the notes.** Present aloud from the speaker
   notes, stopwatch running, and write the real time of each section next to
   its budget (the section's `estimated_seconds` sum, or its share of the
   slot). A section more than 20 % over is cut on the slides, not by talking
   faster.
2. **Reveals and demo.** Step through every reveal sequence in presenting
   mode: nothing may jump between steps. Run the demo on the presenting
   machine and network, as they will be on the day.
3. **Demo fallback.** Prepare one slide per key demo step with a cropped
   screenshot (recipe D in [design.md](design.md)), placed right after the
   live demo slide and named in its notes ("Si la démo échoue : slide 9").
   A frozen demo then costs ten seconds, not the meeting.
4. **Shortened path.** Decide which slides to skip if the slot is cut by a
   third, and mark them in the notes of the slide before ("Si 20 min :
   passer de 7 à 11"). Never skip the summary, the ask or the closing.
5. **Cold read.** Give someone who did not prepare the deck only the titles
   in order and the closing slide. Ask what they retain and what they would
   decide. If the answer differs from the thesis, fix the titles (see the
   title-reading test in [writing.md](writing.md)), then repeat: the room
   will remember even less than this reader.

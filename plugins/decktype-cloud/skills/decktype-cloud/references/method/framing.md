# Framing a deck

Read this before the outline. Framing takes one minute and decides most of the
quality: a well-built deck for the wrong decision is a bad deck.

## 1. The six things to know

| Question | Why it changes the deck | Default when unknown |
| --- | --- | --- |
| **Use**: raise, sell, decide, report, teach, inspire or inform? | Picks the playbook, hence the structure | Infer from the brief; otherwise [playbooks/general.md](playbooks/general.md) |
| **Mode**: presented, read alone, or both? | Fixes density, title length, notes | Both |
| **Audience**: who, how many, what they already know, who decides | Picks the vocabulary, the evidence, the register | Informed non-specialists; the decider is not the person who asked for the deck |
| **Outcome**: what must they decide, sign, remember or do afterwards? | Becomes the `thesis`, the `ask` and the `closing` | Write the most plausible outcome and state it as an assumption |
| **Constraints**: duration, slide limit, language, brand, trame, format (16:9, A4, portrait carousel) | Fixes the length and the template set | 16:9, the language of the user's request, the active theme |
| **Material**: what facts, figures, cases, images the user actually has | Bounds the claims; decides what to research and where `XX` goes | The conversation and the supplied files; public context facts may be researched with their source ([core.md](core.md), section 6b); the user's own business facts never |

Two more questions matter for some uses only:

- **Culture**: French, US or international audience (register and order, see
  [core.md](core.md) section 7).
- **Recurrence**: one-off or repeated every period (a recurring deck becomes a
  trame with data bindings, see [playbooks/reporting.md](playbooks/reporting.md)).

## 2. Ask once, or not at all

- Ask **one grouped round** of questions, only when the answer changes the
  structure (the use is ambiguous between selling and deciding, the outcome is
  unclear, the audience is unknown and the register depends on it).
- Ask with options, not open questions: "Is this deck presented live, sent
  before the meeting, or both?" beats "How will you use it?".
- Never ask for what the brief already says, what a default covers, or what
  only affects wording.
- If the user says "go" or gives no answer, apply the defaults above, write
  your assumptions in one line at the start of your reply ("Assumed: sales
  proposal, read and presented, French buyer committee, 12 slides"), and
  build.
- Missing facts are not questions to block on. Research the public ones
  with their source ([core.md](core.md), section 6b); ask once for all the
  user's own facts (figures, customers, results); write `XX` for what remains
  and list each location at delivery.

When the user supplies a full outline or a trame, the framing is theirs:
apply the method inside it, flag only what costs them (a missing `ask`, a
closing "Thank you"), and do not restructure without being asked.

## 3. Route to a playbook

| Signals in the brief | Playbook |
| --- | --- |
| investors, fundraising, seed, Series A, pitch deck, demo day, business angels, levée | [investor-pitch.md](playbooks/investor-pitch.md) |
| prospect, client, proposal, offer, propale, appel d'offres, soutenance commerciale, demo, renewal, QBR | [sales.md](playbooks/sales.md) |
| recommendation, business case, committee, COMEX, CODIR, board, go/no-go, budget request, note de cadrage | [decision.md](playbooks/decision.md) |
| monthly, weekly, reporting, KPI, business review, COPIL, steering, status, post-mortem, investor update | [reporting.md](playbooks/reporting.md) |
| training, workshop, course, onboarding, webinar, formation, atelier, module | [training.md](playbooks/training.md) |
| keynote, talk, conference, launch, all-hands, plénière, company presentation, soutenance de thèse, LinkedIn carousel | [keynote.md](playbooks/keynote.md) |
| none of the above, or mixed | [general.md](playbooks/general.md) |

When two playbooks fit, the **outcome** decides: a client deck that asks for a
go is a sales deck; an internal deck that asks for budget is a decision deck;
a quarterly review that asks for a decision is a reporting deck whose last
section follows the decision playbook.

## 4. Turn the framing into an outline

1. Write the **one sentence** the audience must leave with. That sentence is
   the `thesis` (or the learning objective, or the reporting headline).
2. List the messages that support it, one sentence each, in the order of the
   playbook's arc. Each message becomes a slide title (see
   [writing.md](writing.md)).
3. Read the titles alone, in order. If they do not tell the argument, fix the
   outline before choosing any template.
4. Assign a role to each message ([core.md](core.md) section 5), then a
   composition ([design.md](design.md), "From role to slide").
5. Move everything that supports a message without being needed by the main
   line to the `appendix`.

With the `story.outline.edit` capability, store this outline in the deck with
`deck outline` (see `story-outline.md` of the local `decktype` skill): objective,
audience and messages are kept with the file and survive later edits.

## 5. Show the plan before building when it is worth it

For a deck over about ten slides, or when the framing rested on assumptions,
show the outline (one line per slide: role, title) and build right away unless
the user asked to validate first. Showing it costs nothing and catches a wrong
assumption before the slides exist; waiting for approval costs a turn, so do it
only when asked or when an assumption is risky (wrong decision, wrong
audience).

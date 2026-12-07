# Elements: shapes, lines, icons, decors, stickers, illustrations, charts, tables and photos

The Elements bank is what the app inserts from its Elements panel, in eight
kinds: preset shapes (basic shapes, arrows, stars and banners, flowchart,
speech bubbles, equations, buttons), lines and connectors, every icon of the
registry, decor motifs, color stickers (emoji drawings in nine groups),
illustrations (hand-drawn characters), chart presets and table presets.
`deck elements` gives an agent the same bank: a search that turns an intention
into a reference, the complete element to write, and a command that inserts it
on a slide in one step. Use it instead of composing by hand: a preset shape is
a `path` of dozens of commands, and a sticker is a drawing no agent can write.

The bank adds nothing to the format. What it answers is an ordinary free
element: a `shape` (`rectangle`, `ellipse`, `triangle` when the format has the
primitive, `path` otherwise, `line` for a straight line), an `icon`, a
`decor`, an `image` (a sticker or an illustration is one PNG stored in the
bundle), a `chart` or a `table`.

Read `deck capabilities --json` first:

- `elements.bank`: `deck elements list` and `show` for `shape`, `line`, `icon`
  and `decor`. Without it, use `deck icons list` and the shapes of the format
  cheatsheet.
- `elements.add`: the four other kinds (`sticker`, `illustration`, `chart`,
  `table`) and `deck elements add`. Without it, the bank has four kinds and an
  element is written from `show` only.
- `elements.photos`: stock photos, a ninth kind (`photo`) that is not in the
  bank: they are searched and downloaded through Decktype Cloud. See
  [Stock photos](#stock-photos). Without it, use an image the user provides
  (`deck image add`).

## Find a reference

```sh
deck elements list --query "flèche courbe" --json       # every kind, French or English
deck elements list --kind shape --query flowchart --json
deck elements list --kind sticker --query fusée --limit 5 --json
deck elements list --kind illustration --json            # 36 characters, told apart by their keywords
deck elements list --kind chart                          # human output: reference, then labels
deck elements list --kind icon --query growth --limit 10 --json
```

- `--query` is case and accent insensitive, in **French or English**; with
  several words, every word must match. A word matches the **start of a
  word** (`fl` finds `flèche`, `row` does not find `arrow`) of a name, a
  label, a keyword or, for a shape, the name of its family.
- `--kind` keeps `shape`, `line`, `icon`, `decor`, `sticker`, `illustration`,
  `chart` or `table`; `--limit` keeps at most that many rows **per kind**.
  `bank` gives the size of the whole bank and `matched` what the query found,
  per kind, even when `--limit` truncates.
- Each row carries `id` (`<kind>/<name>`, the reference to pass to `show` and
  `add`), `label` and `label_fr`, the English `keywords` and the French
  `keywords_fr`, and for a shape its `family`, for a sticker its `group`
  (`smileys`, `people`, `nature`, `food`, `travel`, `activities`, `objects`,
  `symbols`, `flags`). An icon has no label and no French keywords: its name
  stands for it, and its keywords are the registry tags.
- Icons, stickers and illustrations come ranked: the exact name, then what the
  query names (a word of the name or of a label, in English or French), then
  what a keyword only describes; whole words before starts of words. Take the
  first rows. `deck icons list` remains the listing of the icon registry
  alone, in English.
- With 1,595 stickers and 1,799 icons, always pass `--query` or `--limit`.
- No match? Try a synonym or a more general word. Never invent a reference.

## Insert an element in one step

```sh
deck elements add mon-deck.deck sticker/rocket --slide 2 --json
deck elements add mon-deck.deck illustration/peep-07 --slide 2 --x 1280 --y 420 --height 500 --json
deck elements add mon-deck.deck chart/stacked-bars --slide 3 --width 1200 --json
deck elements add mon-deck.deck table/comparison --slide 4 --json
```

`add` writes the element on the slide (numbered from 1, like `deck render`),
on top of the others, as the app inserts it: same size, colors of the deck
theme, and the deck language for the example cells of a table and the decimal
separator of a chart. The bundle is rewritten in place; no `zip`, no
`deck regenerate`. It works on a free slide and on a bound one, where the
element stays free and survives regeneration.

- Without placement options the box is centered. `--x` and `--y` are the left
  and top edges of the box in slide points (`transform.x`, `transform.y`);
  give one of `--width` or `--height` and the other side keeps the proportion.
- The answer has `deck`, `slide`, the `id` and labels of the reference, and
  `element` as written: keep `element.id` to retouch it later with
  `deck patch` (`set_transform`, `set_element_kind`, `set_z_index` on that
  element id).
- **Sticker or illustration**: `add` rasterizes the drawing (1024 px for a
  sticker, 1620 px on the longer side for an illustration), stores it once as
  `assets/<name>.png` and inserts an `image` that references it with
  `fit: contain`. `asset` reports `entry`, `width`, `height`, `bytes` and
  `reused` (the bundle already held it: adding the same sticker ten times
  stores one PNG). No system tool is needed.
- **Chart or table**: the preset arrives with demo data. Copy `element.kind`,
  put your `categories` and `series`, or your `rows`, in it and send the whole
  object with `set_element_kind` in a patch (it replaces the kind entirely);
  or use `show` below and write the element with your data in one pass.
- A reference that names nothing, a slide the deck does not have, or a box
  out of reach (a side or a corner beyond 10 times the long side of the
  slide) exits with code 2 and leaves the bundle untouched.
- Commands that write the same bundle (`add`, `deck image add`, `deck patch`,
  `deck regenerate`) are safe one after the other, and take their turn when
  launched together: every insertion lands. One that waited 30 s exits with
  code 2 and writes nothing: run it again.

Then validate and review as usual (`deck validate`, `deck check`).

## Stock photos

With the `elements.photos` feature, `deck elements` also searches free stock
photos and embeds one in a deck. Unlike the eight kinds of the bank, photos
come from the network, through Decktype Cloud, and only when `--kind photo`
or a `photo/...` reference asks for them: every other `deck elements` command
stays offline.

```sh
deck elements list --kind photo --query "team meeting" --json
deck elements list --kind photo --query "réunion d'équipe" --lang fr --json
deck elements list --kind photo --query "mountain sunrise" --page 2 --limit 10 --json
deck elements add mon-deck.deck photo/pixabay:195893 --slide 2 --json
deck elements add mon-deck.deck photo/pixabay:195893 --slide 2 --x 960 --y 0 --height 1080 --json
```

- **Sign in first**: both commands use the session of `deck cloud login`. Any
  plan works, the free one included. Without a session the command exits with
  code 2 and says to run `deck cloud login`: ask the user to do it, never
  work around it.
- **Search**: `--query` is required, 1 to 100 characters, a few concrete
  words (`office window`, `handshake`). Pass the language of the query with
  `--lang fr` or `--lang en` (the default): the search is not the bank's,
  and words read in the wrong language find little. `--limit` is 1 to 50
  photos per page (20 by default) and `--page` the page to read, from 1.
- The answer has `attribution` (`text` and `url`), `page`, `total_pages`,
  `total` and `elements`: one row per photo with `id` (`photo/<name>`, the
  reference `add` takes), `width` and `height` of the original in pixels,
  `author`, `keywords` (the English tags of the provider), `source_url` and
  `preview_url`.
- **Credit**: when you show the user photos to choose from, show the
  `attribution` text and its link with them.
- `preview_url` is a 640 px preview to look at before choosing. It expires
  within a day. **Never write a preview URL, or any URL, in a deck**: an
  `image` element references a file of the bundle, and only `add` puts a
  photo there.
- **Insert**: `add` downloads the photo, stores the copy in the bundle as
  `assets/<provider>-<number>-<digest>.jpg` (or `.png`; read the exact name
  in `asset.entry`) and inserts one `image`
  element that references it with `fit: contain`, centered and fitted within
  half of each side of the slide, its proportion kept. `--x`, `--y`, `--width`
  and `--height` place and size it like any other element. `asset` reports
  `entry`, `width`, `height`, `bytes` and `reused`; keep `element.id` to
  retouch it with `deck patch`.
- The embedded copy may be smaller than the `width` and `height` of the
  search (up to 1280 px on the longer side unless the service has the
  original): size the element from `asset`, not from the listing.
- **A photo already in the bundle is reused**: adding the same reference again
  inserts another element over the stored file, with no download and no
  session. To use one photo on several slides, `add` it on each. Only the
  file `add` stored counts: an image you named after a photo is not reused,
  and `photo/<name>` never inserts another asset of the bundle.
- **Daily allowance**: an account has a number of searches and of downloads
  per 24 hours (200 and 100 unless the service says otherwise). Search with
  intent, read one page before asking for the next, and download only the
  photo you will keep. When the allowance is used up the command exits with
  code 2 and says so: tell the user, use an image they provide, or continue
  without the photo.
- Other refusals are explicit too, all with code 2 and an untouched bundle:
  the session expired (`deck cloud login` again), the photo service is busy or
  not responding (retry later), photos are not available on this Decktype
  Cloud yet, the reference names no photo, the slide does not exist.
- `deck elements show photo/...` answers nothing: a photo has no element
  before it is downloaded.

To fill a template `image` slot with a stock photo, `add` it on the slide to
get its `asset.entry`, write that entry in the slot, then remove the free
element `add` created (`delete_element` with `element.id` in a patch) if you
do not want both.

## Write the element yourself

```sh
deck elements show shape/rightArrow --deck mon-deck.deck --json
deck elements show chart/donut --deck mon-deck.deck --json
deck elements show line/elbow-arrow --json
```

The answer has `id`, the labels and `element`: a complete free element with a
fresh `id`, a `transform` centered on the slide and the `kind` object.

1. Pass `--deck` so the colors and the language are the deck's and the box is
   centered on its page; without it the default theme, a 1920 x 1080 slide and
   the language of a new deck are used.
2. Edit `element` if needed (data of a chart, cells of a table, colors), then
   append it to the `elements` of the slide (painting order: last is on top):
   in `deck.json`, or with `deck patch` and
   `{"op": "insert_element", "slide": "<slide ULID>", "index": null, "element": {...}}`
   (`index` 0 puts it under everything). Run `show` once per element: each
   call answers a new `id`.
3. Set `transform.x` and `transform.y`, and resize `w` and `h` freely: a
   `path` stretches with its box. Keep the ratio of `w` to `h` that `show`
   answered to keep its proportions: square for most shapes, wider or taller
   for a few (a rectangle, a double arrow, a bracket).
4. Validate and review as usual (`deck validate`, `deck check`).

For `sticker/<name>` and `illustration/<name>`, `show` answers the metadata
(`group` for a sticker), the `image` element as it would be inserted and
`asset` (`entry`, pixel size, `reused` when the bundle given by `--deck`
already holds it), but writes nothing: `note` gives the `deck elements add`
command that stores the image. A patch cannot carry an asset.

## `add` or `show`

| Need | Use |
| --- | --- |
| A sticker or an illustration | `add`, always: it writes the PNG and the element together. |
| A stock photo | `add`, always: it downloads the file and embeds it. |
| One element as the app inserts it, placed and sized by options | `add`. |
| A chart or a table with your own data, a recolored shape | `show`, edit `element`, write it once. Or `add`, then `set_element_kind`. |
| An element under the others (a decor behind the content) | `show` and write it first in `elements`, or `add` then `set_z_index` to 0. |
| Several elements in one reviewed patch, or a `--dry-run` first | `show` and `deck patch`. |

## How each kind arrives

- **Filled shape**: `fill` is the theme accent, no stroke. Recolor with a theme
  role.
- **Shape made of lines only** (arc, brackets, braces): no `fill`, a `stroke`
  in the accent. Do not add a fill: it would close the lines.
- **Shape with inner lines** (cube, cylinder, smiley, flowchart symbols with
  bars, action buttons): accent `fill` plus a `stroke` in the background
  color, which draws the inner lines as gaps. Keep that stroke, and give it
  the color the shape sits on when it is not the slide background.
- **Line or connector**: a `line`, or an open `path` for the elbow and curved
  connectors, stroked in the text color; arrowheads are `marker_start` and
  `marker_end`. To aim a straight line at two points, write `from` and `to`
  as in the format cheatsheet; for a connector, set the box so its top left
  and bottom right corners are the two ends.
- **Icon**: the registry icon in the accent; conventions in
  [icons.md](icons.md).
- **Decor**: a generative motif in the accent over half the slide. It is a
  background texture: place it first in `elements`, under the content.
- **Sticker**: a square `image`, 16 % of the slide height. A sticker carries
  its own colors: it does not follow the theme.
- **Illustration**: an `image` 30 % of the slide height, a character drawn in
  black lines, which a dark background hides.
- **Photo**: an `image` over a JPEG or PNG of the bundle, within half of each
  side of the slide. Enlarge it, crop it or send it behind the content like
  any image.
- **Chart** (`bars`, `stacked-bars`, `lines`, `area`, `pie`, `donut`,
  `scatter`): a 960 x 540 `chart` with two demo series in the theme palette.
  Fields in the format cheatsheet.
- **Table** (`header`, `plain`, `comparison`): a `table` with example cells in
  the deck language, reduced to fit a page smaller than itself. Fields in the
  format cheatsheet.

A reference that names nothing exits with code 2 and points back to
`deck elements list`.

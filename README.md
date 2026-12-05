# first-shot

> いい絵を、一発で。 — Land the picture you asked for, on the first shot.

A single-purpose skill that makes image generation in Muse land the way you
actually asked for it — fewer garbled signs, no surprise logos, the
composition you described.

## What it does

Before generating, it expands your request into 7 slots:

1. **Subject** — one main subject, named concretely
2. **Place & moment** — where, and when
3. **Composition & camera** — shot size, angle, foreground vs background
4. **Light** — source, direction, hardness
5. **Color & material** — 2–3 dominant colors, the key materials
6. **Style anchor** — exactly one register (e.g. "35mm film still")
7. **Exclusions** — what must NOT appear (text, watermark, logos, extra people)

Then it adds the part other prompt skills skip: **generate, look at the
result at full size, and fix exactly one slot per retry.** A full rewrite
re-rolls everything that was already right, so it is banned.

And when an image already exists and only one thing about it is wrong, it
switches to edit mode instead of regenerating: **CHANGE:** (exactly one
thing) + **ADAPT:** (shadows, reflections and light spill that must follow
the change, only as far as staying natural requires) + **PRESERVE:**
(everything else already right, listed explicitly and repeated on every
retry). You only name the change — the skill builds the lists itself.
Tested in Muse: a barista's apron recolored navy → dark green with the
person, pose, hands and window light held.

It is also built to stay out of the way: if another skill or workflow owns
the image, it defers — unless you name first-shot for the request, in which
case it supplies the prompt discipline and the edit form while the workflow
keeps its own rules. If you wrote a complete prompt yourself, it uses it
as-is; it asks no intake questions.

## Install (Muse)

Copy the folder into your skills directory:

```
cp -r skills/first-shot ~/workspace/custom-skills/
```

One file (`SKILL.md`), no scripts, no API key, no external service, no
registration. It works with Muse's own image generation — and because it
is a single text file, fixing or tweaking it is editing one line.

## Before / After (tested in Muse)

Same subject, one-line prompt vs the 7-slot prompt. Left: one-liner.
Right: first-shot.

**Back alley after the rain — background plate for a video**

![alley before/after](examples/alley-before-after.jpg)

The one-liner came back pretty but covered in signs and text. The 7-slot
version came back exactly as asked: shuttered shops, one lantern-lit shop,
steam from a drain, zero text — usable as a background plate.

**Barista at work — a person**

![barista before/after](examples/barista-before-after.jpg)

The one-liner gave a non-Japanese barista, an English menu board and
brand-like bags everywhere. The 7-slot version gave the specified Japanese
barista, navy apron, milk poured with both hands, window light only — and
no text or logos at all.

## Evidence (all generated in Muse, first try unless noted)

**Japanese text — 10 of 10 exact, including small print, vertical
writing and a handwritten-style notice**

![Japanese text examples](examples/japanese-text.jpg)

**Face consistency — the same person in a new scene
(5 scene changes, 4 people, judged by eye)**

![Face consistency examples](examples/face-consistency.jpg)

**Preserve edits — change one thing, keep everything else
(car colour; cardigan colour)**

![Preserve edit examples](examples/preserve-edits.jpg)

## What it is not

- It does not raise the model's raw beauty. Muse's image generation is
  already strong on a one-liner. What this fixes is **control**: the
  artifacts and extra elements that make a picture unusable in real work.
- It is model-agnostic plain language — no `--ar`, no weight brackets, no
  syntax from other generators.
- Benchmarked in Muse against a "main tool" bar (usable within
  3 generations, ≤2 user messages): instruction following with counts
  and exclusions (dice showing exactly 5/3/1; exactly 3 books + 1 red
  mug, blank spines), preserve edits (apron, tulips, a cardigan, a car),
  an ADAPT edit
  (storefront recolor with reflections following), Japanese text
  (10 of 10 exact in one try: signs, posters with small print, a menu
  board with prices, a shop curtain, a product label, a station sign,
  vertical writing on a book cover, and a handwritten notice; longer
  text can also be composited as real text afterwards), and
  consistency (a ceramic fox across scenes; faces across scenes:
  5 changes, 4 different people, all judged the same person by eye).
  Three sequential
  edits on one image held the scene without drift; one edit aimed at
  the wrong one of several similar buckets, which is why the skill now
  pins edit targets by position. Not yet tested: paragraph-length
  Japanese text, and head-to-head runs against
  other image models. The refine loop caps
  at 3 retries; if it still fails, change the composition instead of
  adding more adjectives.

## License

MIT

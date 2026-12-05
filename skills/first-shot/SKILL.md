---
name: first-shot
description: Write image-generation prompts that raise output quality in Muse, and fix images that came out wrong without breaking what was right. Use when generating an image in Muse, or when fixing/editing a generated image: expand the request into the 7 slots below, generate, inspect at full size, and fix one thing at a time in CHANGE/PRESERVE form. Do not use when another skill or workflow owns the image task (unless the user names this skill for the request), or when the user supplied a complete prompt verbatim. Single-purpose: land the picture you asked for on the first shot — and keep it when you fix it.
---

# First Shot

A vague prompt gets a vague picture. Quality comes from specifying, in this
order, the things the model would otherwise guess — and from looking at the
result and fixing exactly one thing per retry.

## Stay out of the way

- Priority is the user's call, made per request: if the user names this
  skill for a request ("use first-shot for this"), it applies even where
  another workflow would own the image — the workflow keeps its own
  rules for the deliverable, and this skill supplies the prompt
  discipline and the edit form. Without that naming, defer as follows.
- If another skill or workflow owns this image (avatar, product photo,
  video frames, a design tool), defer to it. This skill only fills gaps;
  it never overrides a governing workflow.
- If the user supplied a complete prompt, use it as-is. Do not re-expand
  it into the slots.
- Fill only the slots the request leaves open. Anything the user already
  specified stays exactly as specified.
- Ask nothing. No intake questions, no forms: fill the slots silently
  from the request and context, and generate.

## The 7 slots (fill every one before generating)

1. **Subject** — one main subject, named concretely. Not "a nice cafe" but
   "a two-seat wooden cafe table by a window". One focal point only; extra
   elements are background, say so.
2. **Place & moment** — where, and when: season, time of day, weather.
   "Rain just stopped, 9pm" beats "night".
3. **Composition & camera** — shot size (close-up / wide), angle (eye level /
   low angle), and what sits in foreground vs background. Name a lens feel
   when it matters ("50mm, shallow depth of field").
4. **Light** — source, direction, hardness. "Warm practical light from a
   desk lamp on the left, soft shadows" — never just "good lighting".
5. **Color & material** — the 2–3 dominant colors and the key materials
   (brushed steel, worn leather, wet asphalt). Materials are what make an
   image feel real instead of plastic.
6. **Style anchor** — one reference register: "documentary photo",
   "35mm film still", "flat vector illustration". One only; mixing styles
   blurs the result.
7. **Exclusions** — what must NOT appear: no text, no watermark, no extra
   fingers, no duplicate people, no logo. Text inside images is the most
   common failure: if words are needed, keep them to 1–3 short words or
   plan to composite real text afterwards. Exception: when text is the
   point of the image (a sign, a label), quote the exact text verbatim,
   keep it short, and name its placement — never paraphrase it.

## Rules

- Replace empty praise words ("beautiful", "stunning", "high quality",
  "masterpiece") with the concrete detail they were hiding. If a word
  doesn't change the picture, delete it.
- Numbers help: counts, sizes, ratios ("three chairs", "twice as tall").
- Keep the prompt in one language; do not mix model-specific syntax from
  other generators (no `--ar`, no weight brackets) — plain sentences work.
- Decide the aspect ratio from the destination before generating, not by
  cropping afterwards.
- Reference images: give each one a role in one line — what it controls
  and what it must not control ("Image 1 = the product's shape and color;
  ignore its background"). An unlabeled reference controls everything,
  including the parts you wanted changed.

## The refine loop (this is where the quality actually comes from)

1. Generate once from the 7-slot prompt.
2. Look at the result at full size. Check, in order: subject is right →
   composition → light → artifacts (hands, text, duplicated objects,
   warped geometry).
3. Fix ONE slot per retry — the slot that caused the worst defect — and
   regenerate. Never rewrite the whole prompt; a full rewrite re-rolls
   everything that was already right.
4. Stop at 3 retries. If it still fails, change the composition slot
   (different angle or shot size) instead of adding more adjectives.

## Fixing an image (edit mode)

When the image exists and something about it is wrong, do not regenerate
from a fresh prompt. Edit in this form instead. The user should only have
to name the change — build all three lists yourself, from the original
request and from inspecting the image:

- **CHANGE:** exactly one thing — the defect, named concretely
  ("the apron color, navy → dark green").
- **ADAPT:** what the change physically forces to follow, adjusted only
  as far as staying natural requires — the changed object's shadow and
  reflection, light spill and color cast on nearby surfaces, contact
  edges. Nothing beyond what the change forces belongs here.
- **PRESERVE:** everything unrelated to the change and already right:
  subject identity and face, pose, composition, light, and any text or
  details that came out correct. List them explicitly, and repeat the
  full PRESERVE list on every retry — an unlisted element is treated as
  free to change.
- One CHANGE per edit, same rule as the refine loop. When several
  similar objects are in the frame, pin the CHANGE target by its
  position or a neighbour ("second bucket from the right"), not by
  description alone — a loose description can land on the wrong twin.
  If the edit still
  misses after 3 tries, say so instead of quietly re-rolling the whole
  image. If a change forces the ADAPT list across the whole frame
  (day → night), it is a regeneration, not an edit: say so and use the
  7 slots instead.

## Pre-delivery check

- [ ] Subject matches the request, nothing extra invented
- [ ] No garbled text, watermark, or logo
- [ ] Hands / faces / repeated objects free of artifacts
- [ ] Light direction is consistent across the frame
- [ ] Aspect ratio matches the destination
- [ ] For edits: everything on the PRESERVE list is unchanged, and ADAPT
  items moved only as far as the change required

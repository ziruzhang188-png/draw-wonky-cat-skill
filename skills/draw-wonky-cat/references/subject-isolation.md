# Subject Isolation and Occlusion

## Candidate scan

Before styling, scan the full image and identify every cat-like region. Classify each as:

- real cat: coherent fur texture, connected body mass, plausible ear/tail/limb relationships;
- possible real cat: partially hidden or too small to confirm;
- distractor: plush toy, printed cat, pillow pattern, photo, reflection, shadow, clothing, or furniture shape.

Default to the largest coherent foreground real cat unless the user selects another. Do not count a cat-like print or plush as a second animal.

## Isolation card

Record internally:

```text
Target region: [left/center/right + upper/middle/lower + rough fraction of frame]
Visible parts: [body/head/ear/face/eyes/paws/tail]
Hidden parts: [list]
Facing/action: [front/side/away/tucked/grooming/sleeping/etc.]
Occlusion type: [self-occlusion / person / furniture / bedding / crop]
Include: [visible cat shapes, coat patches, pose-defining contact]
Exclude: [people, feet/hands, furniture, bins, shelves, plushes, prints, loose objects]
Confidence: [high/medium/low]
```

If two real cats are similarly plausible and the request is singular, ask which one. Otherwise proceed without interrupting.

## Occlusion rules

- Preserve visibility state. Hidden means absent from the drawing, not reconstructed.
- Never invent eyes or a face for a rear-facing, tucked, buried, cropped, or covered head.
- Preserve self-occlusion: a head buried in the body stays buried; a tail crossing the body stays in front/behind as observed.
- Infer only enough hidden body continuity to close a simple silhouette. Do not add unseen legs, paws, ears, or tail segments.
- Remove external clutter and occluders unless an object is essential to the action. Do not transfer an occluder's color or edge into the cat.
- When a person touches or overlaps the cat, exclude the person and reconstruct only the simplest cat boundary supported by fur edges on both sides.
- When the cat occupies less than half the frame, enlarge and recenter it in the output without changing pose or facing direction.

## Failure checks

Reject when the result:

- selects a plush, print, pillow, reflection, or background cat-like object;
- combines parts from multiple candidates;
- includes a human foot, hand, clothing, furniture, bin, shelf, or bedding as part of the cat;
- flips the cat toward the camera or invents a face;
- invents hidden legs/paws or exposes a buried head;
- changes the visible coat-block order because of shadows or nearby objects;
- recreates the photographic room instead of isolating the cat on the skill background.

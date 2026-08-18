# Prompt Recipes

## Base edit prompt

```text
Use case: aggressive photo-to-doodle style transfer.
Input: Image 1 is the only identity reference and edit target.
Primary request: Redraw this exact cat as an original, deliberately clumsy comedy caricature—not a polished pet portrait.
Subject isolation: target only [target region and real-cat description]. Visible parts are [list]. Hidden parts are [list]. Facing/action is [description]. Preserve this visibility and self-occlusion; never invent a hidden face, eye, paw, or limb. Exclude [people/furniture/bins/bedding/plushes/prints/other distractors] completely.
Identity lock: preserve [exact coat-color map], [eye color], [ear/tail traits], [pose/action], and [important prop]. Never borrow colors or features from another cat.
Comic system: use [primary distortion] plus [supporting distortion 1] and [supporting distortion 2]. Make the face visibly off-axis, the expression strong, and the body squat and blunt. Preserve semantic pose, not realistic anatomy.
Construction: assemble the cat from three to five lopsided shapes; use wedge paws and a simple bent-tube tail where compatible with the source.
Abstraction tier: [soft-sketch 30% / wonky-comic 60% / full-chaos 90%]. Insert exactly one matching construction recipe below.
Rendering profile: [thick-unstable-ink / midweight-naive-ink / chunky-naive-ink / soft-digital-ink / rough-crayon / light-pencil]. Insert exactly one matching medium recipe below; do not blend profiles accidentally.
Narrative finishing: preserve and exaggerate [source prop], or add [one inferred prop] physically connected to [mouth/paw/pose]. The prop must create a secondary joke and stay smaller than the face.
Background system: [cream/peach/dusty-pink/pale-sage/misty-blue/dusty-lilac/other soft contrasting hue] + [cloud-halo/corner-wash/soft-oval/two-tone-blocks/ground-and-sky/brush-window/mostly-paper] + [one primary motif], optionally supported by [one minor motif]. Render it in the selected medium, preserve an irregular paper halo, use five to twelve asymmetrical marks in two or three accent colors, and keep strong contrast with the cat. Do not sample the source room, repeat the previous output's exact combination, or default to yellow polka dots.
Composition: one cat, square canvas, cat-dominant hierarchy, selected variable background, no comparison collage.
Avoid in default tier: exact skull/jaw tracing, eye sockets, eyelids, tear ducts, multiple catchlights, nose bridge, lips, chin modeling, separated toes, claws, knuckles, joints; also avoid the opposite extreme of one symbol-like head blob, dot-only features, featureless tube legs, and undifferentiated paddle paws. Always avoid centered beautiful face, neutral expression, changing coat colors, fur strands, realistic shading, glossy eyes, smooth gradients, clean vector curves, uniform outlines, anime, 3D, text, logo, signature, watermark, extra objects or animals.
```

## Mode insertions

### soft-sketch — 70% realism / 30% abstraction

```text
Use a mild crooked facial axis and one supporting body simplification. Keep the source mood but make it slightly awkward. Apply the chosen rendering profile independently.
```

### wonky-comic — 40% realism / 60% abstraction — default

```text
Spend realism on broad head silhouette, ear placement, pose, limb direction, tail path, coat map, and prop contact. Spend abstraction on internal features and limb ends. Simplify the head into two or three joined curves; tilt the feature axis and make cheeks uneven. Use unequal flat oval/bean eyes filled with the real eye color plus plain pupils—no highlights, iris rings, eyelids, or sockets. Use one blunt dab nose with no nostrils, two thick muzzle blobs, and one short crooked mouth mark. Use tapered tube legs and plain rounded mitten/wedge paws with no toe grooves on top-facing paws; add pad dots only for a clearly visible underside. Collapse the torso into one dominant bean plus at most one overlap. Retain observed outer structure without restoring internal anatomy. Apply the chosen rendering profile independently.
```

### full-chaos — 10% realism / 90% abstraction

```text
Push face skew, eye mismatch, muzzle displacement, expression, and body collapse to an extreme but affectionate cartoon. Keep exact coat map, pose, prop, anatomy counts, and recognizable identity. Apply the chosen rendering profile independently; avoid horror.
```

## Rendering profile insertions

### thick-unstable-ink — default

```text
Render with a relatively thick gray-brown digital brush averaging 2–3.2% of head width. Make width visibly unstable inside every major contour: local sections fluctuate from about half to one-and-a-half times the average. Include pressure bulges, narrow pinches, blunt starts, soft/dry ends, brief gaps, slight retracing, overlaps, and imperfect joins. Use flat-to-lightly-translucent color masses and a few broad wash overlaps. Do not clean lines into a uniform vector outline and do not reintroduce fine facial or paw detail.
```

### midweight-naive-ink — optional

```text
Render with a moderately thick gray-brown digital brush around 1.2–2.2% of head width. Use visible pressure variation, soft/blunt ends, occasional dry gaps, and slightly awkward joins. Use flat-to-lightly-translucent color masses with a little soft edge overlap. Keep broad real structure readable while making internal features thick, simple, and naïve. Avoid both delicate realistic watercolor linework and ultra-thick icon outlines.
```

### chunky-naive-ink — extreme option

```text
Render with a thick, clumsy digital brush and deliberately primitive shape language. Use gray-brown contours about 1.5–4% of the head width, with blunt starts, rounded or dry ends, pressure wobble, and awkward joins. Use mostly opaque or lightly translucent flat color masses and a few broad overlapping washes. Keep eyes as flat leaf/bean shapes, pupils as plain dots/ovals, the nose as one dab, the mouth as one short crooked mark, legs as tubes, and paws as mitten blocks with at most three pad dots. Make the result thick, cute, heavy, and naïve—not elegant, anatomically descriptive, or polished.
```

### soft-digital-ink

```text
Render as a soft digital ink-and-wash illustration. Use warm gray-brown pressure-sensitive contours that swell, taper, fade, split, and sometimes disappear. Use broad translucent watercolor/ink-wash shapes with overlapping opacity, subtle edge pooling, feathered blooms, and occasional dry-brush gaps. Simplify stripes into soft brush marks. Keep edges organically uneven and slightly misregistered. Use a warm translucent background wash with irregular density and a paper-colored halo. Avoid graphite grain, dense hatching, hard scratchy pencil, uniformly opaque fills, black comic inking, or polished vector lines.
```

### rough-crayon

```text
Render with scratchy multiple-pass graphite and coarse wax crayon: overlapping broken contours, uneven pressure, broad scribbled hatching, off-register color, incomplete fill, and large visible paper gaps. Use a scribbled warm pastel background field. Avoid soft watercolor blooms and polished digital smoothness.
```

### light-pencil

```text
Render with thin broken gray-brown pencil lines, sparse soft color, generous visible paper, and mild grain. Keep it flat and naïve, without realistic colored-pencil shading, modeled volume, or detailed fur.
```

## Repair prompts

### Subject-selection repair

```text
Change only subject isolation. Use the largest coherent foreground real cat at [target region] as the sole subject. Preserve its exact facing direction, tucked/hidden parts, self-occlusion, visible coat-block order, and visible tail. Remove all human body parts, clothing, bedding, furniture, shelves, containers, plush toys, printed animals, reflections, and background cat-like shapes. Do not combine candidates and do not invent a face, eyes, paws, ears, or limbs that are hidden in the source. Keep the current drawing style, cat palette, abstraction, and selected variable background.
```

### Identity and coat repair

```text
Change only identity fidelity: restore the exact source coat colors and patch placement on forehead, eyes, cheeks, chest, back, paws, and tail; restore eye color, pose, facing direction, and prop. Keep the current crooked geometry, comic expression, body simplification, selected rendering profile, and composition.
```

### Comedy repair

```text
The result is still a polite pet portrait. Keep identity locked, but make the feature axis visibly crooked, displace the nose/mouth cluster, intensify the expression, and collapse the neck and torso into a squat lopsided mass. Use one primary joke plus at least two supporting distortions. Do not merely change eye sizes.
```

### Digital ink repair

```text
Keep identity, deformation, props, and composition unchanged. Remove hard graphite hatching and stiff pencil grain. Replace them with soft pressure-sensitive gray-brown contours that swell and taper, broad translucent ink-wash shapes, overlapping opacity, feathered or pooled edges, and occasional dry-brush breaks. Do not add realistic shading or polished vector lines.
```

### Simplification repair

```text
The result is still a realistic comic illustration. Keep coat map, pose, expression, prop, palette, and background, but redraw anatomy using primitive thick shapes only: replace the accurate head contour with one crooked blob; replace modeled eyes with flat leaf/bean shapes and simple pupils; replace the nose/muzzle with one dab, up to two thick blobs, and one short mouth mark; replace legs with tubes and paws with mitten blocks. Remove eyelids, iris rings, catchlights, nostrils, lips, chin volume, separated toes, claws, knuckles, and joints. Increase contour width and preserve awkward joins.
```

### Balance repair — target 40/60

```text
Keep identity, palette, expression, prop, background, and medium. Restore broad observed head silhouette, ear placement, muzzle area, limb direction, paw orientation, and tail path so about 40% of real structure remains. Keep internal features much more abstract: flat unequal eye beans with plain pupils and no highlights, one dab nose without nostrils, a thick two-blob muzzle, one short mouth mark, bean torso, tapered tube legs, and plain mitten/wedge paws without top-facing toe grooves. Do not restore eye sockets, eyelids, realistic nose bridge, joints, claws, fur detail, or modeled volume. The result must sit between realistic watercolor portrait and icon-like primitive symbol.
```

### Feature-detail reduction repair

```text
Keep outer silhouette, ears, pose, limb direction, tail, coat map, prop, background, and expression unchanged. Simplify only internal facial features and extremities: replace detailed eyes with flat color beans plus plain pupils and no highlights; replace the nose with one dab and no nostrils; replace the muzzle with two thick blobs plus one short crooked mouth mark; replace paws with plain mitten/wedge blocks and remove toe grooves from top-facing paws. Thicken major contours and increase within-stroke width wobble, blunt ends, gaps, overlaps, and imperfect joins.
```
 
### Clutter-leak repair

```text
Keep the isolated cat unchanged. Delete every remaining source-environment element and any color/edge borrowed from an occluder: people, feet, hands, bedding, furniture, shelves, bins, bottles, plushes, printed cats, room shadows, and photographic background. Restore a clean irregular paper halo and the selected variable background. Do not expose or reconstruct hidden cat anatomy.
```

### Crayon repair

```text
Keep identity, deformation, props, and composition unchanged. Replace soft digital surfaces with scratchy overlapping graphite/crayon contours, coarse wax hatching, uneven pressure, off-register color, incomplete fill, and visible paper gaps.
```

### Finishing repair

```text
Keep the cat identity, deformation, expression, and selected rendering profile unchanged. Add or repair one small pose-aware prop connected to a visible mouth or paw; prefer transforming an existing object. Select a contrasting base color, one layout family, and one primary decoration motif from the variable background system. Preserve an irregular paper halo and five to twelve sparse asymmetrical marks. Do not default to butter-yellow plus round dots; remove floating, repeated, regular, or overly prominent decoration.
```

### Background-variation repair

```text
Keep the cat, pose, identity, abstraction, linework, color fills, and prop unchanged. Redesign only the background. Replace the repeated yellow polka-dot treatment with [contrasting base color] + [layout family] + [primary motif], optionally supported by [minor motif]. Use five to twelve asymmetrical marks with varied scale and spacing, preserve an irregular paper halo, and match the selected rendering medium. Do not recreate the source room, form wallpaper, or compete with the cat.
```

### Sticker variant

```text
Keep the drawing unchanged, remove the paper background, and output a genuinely transparent cutout. No halo, border, text, logo, or watermark.
```

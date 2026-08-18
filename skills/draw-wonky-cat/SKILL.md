---
name: draw-wonky-cat
description: Transform an uploaded cat photo—including cluttered, occluded, off-center, or face-hidden scenes—into a recognizable wonky hand-drawn comedy illustration. Isolates the intended real cat from people, furniture, plush toys, printed cats, and background clutter; preserves visible pose and occlusion without inventing a face; then applies thick width-unstable digital brushwork, simplified features, source-aware props, and a cozy decorated background. Use for 把猫画成抽象手绘、稚拙简笔猫、丑萌猫咪画像、杂乱背景提取猫咪、遮挡猫咪转画、粗笔猫咪、魔性猫漫画、宠物照片转插画. Defaults to 40% realism / 60% abstraction.
---

# Draw Wonky Cat

Turn a real cat photo into an original, funny, deliberately clumsy drawing. Preserve identity through coat map, pose, and relationship—not through realistic facial or paw anatomy. Default to a thick, naïve digital-brush comedy illustration.

Read [references/style-spec.md](references/style-spec.md) before generating. Read [references/background-system.md](references/background-system.md) for every non-transparent output. Read [references/subject-isolation.md](references/subject-isolation.md) whenever the source is cluttered, occluded, contains people or cat-like distractors, contains multiple possible animals, or hides the face. Read [references/prompt-recipes.md](references/prompt-recipes.md) when assembling or repairing a generation prompt.

## Workflow

1. Require at least one usable cat photo. If none is available, ask the user to attach one.
2. Inspect the edit target before generation. Do not assume breed or colors from a filename or from another cat image.
3. Locate the subject before styling. Separate real-animal candidates from plush toys, printed animals, reflections, shadows, furniture, people, and loose objects. Default to the largest coherent foreground real cat when the user has not selected another. For an ambiguous multi-cat image, ask which cat only when two real candidates are similarly plausible.
4. Write a short internal isolation card: approximate subject region; visible cat parts; hidden cat parts; facing direction; occluders; include list; exclude list; and whether face, eyes, paws, and tail are actually visible. Never infer a frontal face from a turned-away or tucked head.
5. Write a short internal identity card: exact visible coat-color map, visible ears and tail, body silhouette and pose, expression or action if readable, and one important source prop.
6. Choose a deformation mode:
   - `soft-sketch`: about 70% realism / 30% abstraction; recognizable anatomy with mild comedy;
   - `wonky-comic`: default; about 40% realism / 60% abstraction; recognizable structure plus visibly simplified funny geometry;
   - `full-chaos`: about 10% realism / 90% abstraction; primitive blobs and maximum but recognizable deformation.
   Use the user's explicit choice; otherwise use `wonky-comic`.
7. Choose a rendering profile independently:
   - `thick-unstable-ink`: default; relatively thick digital-brush contours with strong width wobble, blunt/dry ends, flat simplified features, and soft flat/wash color;
   - `midweight-naive-ink`: optional previous middle-line treatment with slightly more descriptive face and paws;
   - `chunky-naive-ink`: extreme option; very thick contours, flat heavy shapes, bean eyes, tiny blob nose/mouth, tube limbs, and mitten paws;
   - `soft-digital-ink`: softer alternative with pressure-sensitive watery contours, translucent washes, bleeding edges, and dry-brush breaks;
   - `rough-crayon`: retain the existing scratchy graphite and coarse wax-crayon look;
   - `light-pencil`: optional quiet pencil-and-sparse-color treatment.
   Use the user's explicit medium; otherwise use `thick-unstable-ink`.
8. Use the image generation/editing tool with the cat photo as the only identity reference. Do not use a different cat as a style anchor: it can leak coat color, face, or pose.
9. Build the prompt from the isolation card, identity card, deformation mode, and rendering profile. Add one source-aware finishing concept only when it does not conflict with occlusion or a hidden face/paw.
10. Select a background with [references/background-system.md](references/background-system.md): choose base color, layout, and motif separately; favor contrast with the cat; and avoid repeating the previous output's exact combination. Butter-yellow plus dots is one option, never the fixed default.
11. Request one square illustration with the source environment removed and the selected variable background, not a comparison collage unless requested.
12. Inspect subject selection before judging style. Retry if any distractor enters the cat, if visible/hidden parts change, if the facing direction flips, or if a hidden face is invented. Then inspect identity, comedy, prop, texture, background variation, and composition gates. Show the best result and state deformation mode, rendering profile, and background combination.

## Identity invariants

Preserve coat colors and patch placement; eye color unless changing only eye shape; source pose, facing direction, and action; recognizable accessory or prop; and correct counts of ears, eyes, legs, paws, and tails.

Never turn a yellow cat black, a white patch into a dark patch, or a specific pet into a generic breed illustration. Never add clothing, text, extra animals, a new scene, or props beyond the restrained narrative-finishing rules unless requested.

For occluded sources, visible evidence outranks completeness. Preserve the visible silhouette and self-occlusion. Do not invent hidden eyes, nose, mouth, paws, or limbs; do not rotate a rear-facing or tucked head toward the viewer. Remove external occluders from the final composition unless they are necessary to understand the pose.

## Comic deformation system

Use one primary comic device plus at least two supporting distortions. They must cooperate rather than look random.

- Primary options: dramatically uneven eyes, compressed feature cluster, crooked/off-axis face, stretched expression, or absurd roundness.
- Supporting options: shift nose and mouth sideways; tilt the feature axis inside the head; squash the muzzle; make cheeks uneven; shorten the neck; collapse the torso into a potato/bean mass; turn limbs into blunt sticks or wedges; make the tail a simple bent tube.
- Push the expression beyond neutral: confused, offended, alarmed, vacant, smug, or grumpy. Build from the source mood instead of beautifying it.
- Construct the animal with roughly three to five blunt shapes. Preserve semantic pose, not realistic anatomy.

The default `wonky-comic` result must include all four signals: visibly crooked face, uneven feature rhythm, strong readable expression, and squat simplified body.

## Abstraction ladder

Treat percentages as a design target, not a mathematical pixel ratio.

### soft-sketch — 70% realism / 30% abstraction

Retain the broad real head contour, muzzle placement, limb silhouettes, and paw direction. Simplify fur and shading; make one facial proportion funny. Use restrained line wobble.

### wonky-comic — 40% realism / 60% abstraction — default

- Allocate realism unevenly. Spend nearly all 40% realism on outer silhouette, ear placement, pose, limb direction, tail path, coat map, and prop contact. Spend little or none on eye, muzzle, nose, paw, or joint anatomy.
- Preserve the source's broad head silhouette, ear placement, cheek width, seated/sprawled action, limb count and direction, tail path, coat map, and prop contact.
- Simplify the head into two or three joined curves rather than one icon-like blob or a traced skull. Skew the facial axis and cheeks, but keep a recognizable muzzle area.
- Draw eyes as flat uneven ovals/beans filled with the real eye color plus one plain dot/oval pupil. Use no iris ring, highlight, eyelid, socket, tear duct, lash, or spherical modeling.
- Draw the nose as one blunt triangle/bean/dab with no nostrils. Build the muzzle from two thick soft blobs and one short crooked `w`, `u`, or dash; omit nose bridge, lips, teeth, tongue, and chin shading.
- Draw ears as softened triangles with one inner patch and one optional short fold mark.
- Draw legs as simplified tapered tubes that retain their source direction. Draw paws as plain rounded mitten/wedge shapes with no toe grooves on top-facing paws. Add up to three pad dots only when the underside is clearly visible. Never draw separated digits, claws, knuckles, nails, or joints.
- Draw the torso as one dominant bean plus at most one secondary overlap. Use a few broad coat/stripe marks without volume modeling.
- Preserve awkward joins and asymmetry, but keep enough structure that it does not read as a logo, sticker icon, or preschool symbol.

### full-chaos — 10% realism / 90% abstraction

Use the previous extreme primitive grammar: one crooked head blob, leaf/bean eyes with dot pupils, dab nose, zero to two muzzle blobs, tube limbs, mitten paws, and one or two flat torso masses. Preserve only identity anchors, pose semantics, and anatomy count.

## Rendering profiles

Keep medium independent from deformation. Read the profile recipes in [references/style-spec.md](references/style-spec.md).

- Default `thick-unstable-ink`: use a gray-brown digital brush averaging roughly 2–3.2% of head width. Vary local width strongly—about half to one-and-a-half times the average—within the same contour. Use blunt starts, soft/dry ends, pressure bulges, narrow pinches, brief gaps, slight double-passes, overlaps, and imperfect joins. Use flat-to-lightly-translucent color masses. Keep the line visibly coarse and handmade without becoming a uniform logo outline.
- Optional `midweight-naive-ink`: retain the previous 1.2–2.2% head-width contour and slightly more descriptive internal features.
- Optional `chunky-naive-ink`: use a thick gray-brown digital brush, roughly 2.5–4% of head width, with clumsy pressure variation and rounded or dry ends. Use mostly opaque flat color masses and primitive features for the 90% abstraction look.
- Optional `soft-digital-ink`: use soft gray-brown pressure-sensitive contours that swell, taper, fade, and occasionally split. Fill with translucent digital watercolor/ink washes, overlapping low-opacity shapes, feathered or pooled edges, and occasional dry-brush gaps. Keep marks broad and fluid; avoid hard graphite hatching.
- Optional `rough-crayon`: use scratchy multiple-pass graphite or wax-crayon contours, coarse hatching, uneven pressure, off-register color, and visible paper gaps.
- Optional `light-pencil`: use thin broken pencil lines and very sparse soft color without realistic portrait shading.
- For every profile, avoid individual fur strands, realistic volume, glossy eyes, smooth vector curves, and uniform digital outlines.
- Match the background medium to the cat: soft wash for `thick-unstable-ink`, `midweight-naive-ink`, and `soft-digital-ink`; flatter opaque wash for `chunky-naive-ink`; scribbled field for `rough-crayon`; pale paper tint for `light-pencil`. Preserve an irregular unfilled paper halo. Vary hue, layout, and motif using [references/background-system.md](references/background-system.md).

## Narrative prop and decoration pass

After the cat deformation is stable, add a restrained second joke.

- Prefer a source object: turn a ball into a yarn ball, enlarge a carrot toy, simplify a bowl, or make an existing blanket more graphic.
- If no useful source object exists, infer one prop from contact geometry: mouth -> pacifier, tiny fish, leaf, or candy; extended paw -> carrot, yarn, plush toy, or snack; curled body -> tiny cushion or blanket; stacked cats -> one shared toy or one small role-defining object.
- Add at most one invented prop per cat and no more than two prominent props in the whole picture. Keep props physically attached to or immediately beside the relevant mouth or paw.
- Vary the prop across outputs. Do not default every cat to a pacifier, carrot, crown, or fish.
- Add five to twelve small decorative marks in two or three accent colors. Choose one primary motif and at most one supporting motif from the background system. Keep them sparse and asymmetrical; do not treat round dots as the default.
- Keep the hierarchy: cats dominate about 75–85% of visual attention; props support the joke; decorative marks only tune the rhythm.

Do not imitate or name a living artist. Translate references into these general visual rules.

## Acceptance gates

Reject and repair the result if any answer is no:

- Is this exact cat recognizable from coat map, pose, and prop?
- Was the correct real cat isolated, with all people, furniture, containers, bedding, plush toys, printed animals, and other distractors excluded?
- Are facing direction, self-occlusion, and visibility preserved, with no invented face or hidden body part?
- Are the real coat colors preserved, without contamination from another cat?
- Is the facial axis visibly crooked or compressed rather than anatomically centered?
- Does the expression carry a strong joke rather than remain neutral or cute-only?
- Are there at least three coordinated comic changes, not merely大小眼?
- Is the body blunt, squat, and simplified rather than realistically modeled?
- Does the chosen medium read clearly: midweight naïve brush, chunky brush, fluid translucent ink-wash, coarse rough crayon, or light broken pencil—without accidental mixing?
- Does the result match the selected abstraction tier rather than drifting to either neighboring extreme?
- In the default tier, is realism concentrated in silhouette, pose, coat map, tail, and prop contact while eyes, muzzle, nose, and paws remain much more abstract?
- In the default tier, are detail limits respected: flat eye shapes with simple pupils and no highlights; one dab nose with no nostrils; two-blob muzzle; top-facing paws with no toe grooves; and no claws, knuckles, joints, fur strands, or modeled volume?
- Does contour width visibly fluctuate within individual strokes, with blunt/dry ends and imperfect overlaps rather than a stable polished line?
- Does one small prop or amplified source object create a second, pose-aware joke without obscuring identity?
- Does the background use a deliberate base-color + layout + motif combination that contrasts with the cat, fits the selected medium, and avoids a repeated yellow-polka-dot template?
- Is there no realistic fur, polished shading, vector smoothness, text, logo, or watermark?

If identity fails, restore only the coat map, pose, and source prop. If comedy fails, intensify face skew, expression, and body collapse together. If the invented prop feels arbitrary, replace it with a source-aware object attached to a mouth or paw. If medium fails, restate only the selected rendering profile and remove conflicting marks. Decoration must complete the composition, never hide a weak cat drawing.

## Output behavior

- Default to one square `wonky-comic (40% realism / 60% abstraction) + thick-unstable-ink` illustration.
- Offer `soft-sketch` only as a quieter alternative after the strong version.
- Use transparency only for an explicitly requested sticker/cutout; otherwise use a variable soft paper-based background selected from the background system.
- Save final assets inside the project.

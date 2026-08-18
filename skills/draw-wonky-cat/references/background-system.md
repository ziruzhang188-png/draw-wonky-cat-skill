# Variable Background System

Use this system for non-transparent outputs. The background should make the series feel related without making every image look templated.

## Selection order

1. Honor an explicit user request for color, mood, motif, or transparency.
2. Otherwise choose a base family that contrasts with the cat's largest coat-color mass. Do not sample the photographic room.
3. Choose a layout family independently from the base color.
4. Choose one primary decorative motif and optionally one minor supporting motif.
5. If a previous output is visible in the conversation, avoid repeating its exact base-color, layout, and motif combination.

Treat the choice as guided variation, not uncontrolled randomness. Do not default to butter-yellow with round dots.

## Base-color families

Choose one dominant family. Keep saturation soft enough that the cat remains dominant.

| Cat/readability cue | Good starting families |
| --- | --- |
| orange, cream, or warm brown coat | misty blue, dusty lilac, pale sage, warm ivory |
| gray, black, or cool tabby coat | peach, butter cream, muted coral-pink, warm ivory |
| white or mostly pale coat | dusty rose, pale sage, muted sky blue, light terracotta |
| calico or visually busy coat | warm ivory, desaturated mint, pale lilac-gray, soft peach |
| no strong cue | rotate among cream, peach, pink, sage, blue-gray, and lilac |

Butter-yellow is one option, not the default. Avoid a base hue that merges with the largest coat patch.

## Layout families

Choose one:

- `cloud-halo`: irregular painted field around a paper-colored halo;
- `corner-wash`: color enters from two or three corners while the center stays pale;
- `soft-oval`: one loose oval or bean-shaped color mass behind the cat;
- `two-tone-blocks`: two broad imperfect color zones with a torn or brushed boundary;
- `ground-and-sky`: a loose lower ground patch plus a paler upper field, without recreating a real room;
- `brush-window`: one broad rectangular or arched brush patch with uneven edges;
- `mostly-paper`: generous ivory paper with two or three translucent color clouds only.

Do not use a clean gradient, regular wallpaper, centered frame, or photographic environment.

## Decorative motifs

Use five to twelve marks total. Choose one primary family and at most one supporting family:

- short dashes or confetti strokes;
- beans, pebbles, or seed shapes;
- tiny uneven stars or sparkles;
- candy, fish, leaf, flower, or cloud mini-doodles when pose-appropriate;
- small paw-print clusters;
- bubbles, rings, or imperfect circles;
- torn-paper squares or brushy checks;
- curved motion marks or tiny rays.

Marks must vary in size and spacing and stay asymmetrical. Round polka dots are only one motif. Never repeat a regular grid or border.

## Mood mapping

Use mood only as a weak tie-breaker:

- sleepy or curled: `mostly-paper`, `soft-oval`, or `cloud-halo`; low-contrast marks;
- startled or alert: `corner-wash` or `brush-window`; dashes, rays, or uneven stars;
- grumpy or offended: `two-tone-blocks` or `brush-window`; blocks, checks, or blunt marks;
- playful or interacting: `ground-and-sky` or `cloud-halo`; beans, motion marks, or one relevant mini-doodle;
- tucked, rear-facing, or face-hidden: quiet `soft-oval` or `mostly-paper`; decorations must not imply a missing face or limb.

## Prompt fields

State the background decision explicitly:

```text
Background system: [base-color family] + [layout family] + [primary motif], with optional [supporting motif]. Keep an irregular paper halo, five to twelve asymmetric marks, and strong contrast with the cat. Do not use the previous output's exact combination and do not default to yellow polka dots.
```

## Rejection rules

Repair when the background:

- repeats butter-yellow plus round dots without a user request;
- merges with the cat's main coat mass;
- recreates furniture, bedding, walls, or lighting from the source photo;
- becomes a regular wallpaper or decorative border;
- uses more than two motif families or competes with the cat;
- contains a floating prop-like object that could be mistaken for part of the story;
- changes medium independently from the selected cat rendering profile.

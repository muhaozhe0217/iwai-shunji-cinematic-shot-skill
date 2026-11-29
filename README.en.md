# Iwai Shunji Cinematic Shot Skill

Executable rules for how Shunji Iwai shoots people. **One portrait + one scene photo + one line from you** — and it holds up.

`v1.2` · `SKILL.md` format · works with Claude Code / WorkBuddy

> Chinese version → [README.md](README.md)

---

## Showcase

| Dusk · seaside railway · backlit glance | Noon · sea bridge · headwind |
|---|---|
| <img src="examples/01-seaside-railway-sunset.jpg" width="100%"> | <img src="examples/02-seaside-railway-noon.jpg" width="100%"> |

Same person, two scenes — consistent character, believable light, no copy-paste look.

> AI-generated, illustrating style and workflow only. No specific still, character or shot is replicated.

---

## Three steps

**1. Install**

Drop the folder into `~/.claude/skills/iwai-shunji-cinematic-shot-skill/` (Claude Code) or `~/.workbuddy/skills/` (WorkBuddy). Pasting the contents of `SKILL.md` into your system prompt works just as well.

**2. Input**

- **Portrait** — locks identity, hair, wardrobe, apparent age. One clean front or three-quarter view is enough; extra angles only create conflicts.
- **Scene** — supplies mood, time of day, palette and a landmark or two. Do not hand it an image that already has a person in it, or that person gets copied.
- **Your line** — decides what happens in this frame. Who, where, doing what, at what hour.

**3. Say it**

Describe something happening, not adjectives. The more concrete, the steadier the result:

```
[portrait] + [scene]

She has just stepped off the tram and hears someone call her name.
She turns, one hand still on the strap. Dusk, side backlight.
```

Skip "cinematic", "dreamy", "8K" — the skill supplies light, lens, palette, grain and negatives on its own. For finer control there is a fill-in template in [`prompts/prompt-template.md`](prompts/prompt-template.md).

---

## What it fixes

| Common failure | The rule that fixes it |
|---|---|
| Subject shrinks into a dot | Subject first — visible even as a thumbnail |
| Backlight turns into a silhouette | Directional rim light, face still readable |
| Stiff pose, default smile | Design an action event, then the camera |
| Everything crammed into frame | Keep 2–4 narratively useful elements |
| Plastic skin, glassy eyes | Keep skin texture, flyaway hair, clothing wrinkles |
| Every image looks like the same shoot | Same identity, but action, angle and light must change |

---

## Files

```
SKILL.md                              main rules: style, priorities, prompt workflow, QC
references/
  character-realism-and-subject.md    character realism, action causality, subject scale  ⭐ start here
  prompt-debugging.md                 good vs. bad phrasing, failure lookup table          ⭐ start here
  color-grading.md                    split-tone grading: highlights, shadows, skin, green, red
  composition-and-camera.md           camera position, shot size, framing, handheld feel
  scene-recipes.md                    seaside, snowfield, classroom, rooftop and more
  training-samples.md                 7 narrative-style prompt samples
prompts/
  prompt-template.md                  fill-in prompt template
examples/                             generated showcase images
```

---

## Notes

- Describes observable style patterns for original work and study. No specific film still, character or shot is replicated.
- "Subject first" is the default; say so explicitly to switch to environment-led framing.
- Five built-in moods: A cold dreamcore · B soft high-key · C summer seaside · D winter snowfield · E warm golden dusk. See `SKILL.md`.
- Also useful for color grading, storyboards, poster and web visuals, and analyzing an existing photograph.
- Output depends on the model you use. The skill sets a reliable floor, not a ceiling.

Version `v1.2` — see [CHANGELOG.md](CHANGELOG.md).

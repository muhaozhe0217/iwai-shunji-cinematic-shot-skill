# 岩井俊二电影感镜头 Skill · Iwai Shunji Cinematic Shot Skill

`v1.2` · `SKILL.md` · Claude Code / WorkBuddy / any SKILL-capable agent

[中文](#中文) ｜ [English](#english)

---

## 效果 / Showcase

| 傍晚 · 海边铁路 · 侧逆光回望<br>Dusk · seaside railway · backlit glance | 正午 · 跨海大桥 · 迎风<br>Noon · sea bridge · headwind |
|---|---|
| <img src="examples/01-seaside-railway-sunset.jpg" width="100%"> | <img src="examples/02-seaside-railway-noon.jpg" width="100%"> |

同一人物、两个场景：角色不飘，光线不假，每张都不像复制粘贴。
Same person, two scenes — consistent character, believable light, no copy-paste look.

> AI 生成示意图，不涉及任何具体影片的剧照、角色或镜头复刻。
> AI-generated, illustrating style and workflow only — no specific still, character or shot is replicated.

---

## 文件结构 / Files

```
SKILL.md                              主指令 / main rules
references/
  character-realism-and-subject.md    人物真实感与动作 ⭐
  prompt-debugging.md                 有效/无效写法对照、故障定位 ⭐
  color-grading.md                    色彩分区 / color grading
  composition-and-camera.md           机位与构图 / camera
  scene-recipes.md                    场景配方 / scene recipes
  training-samples.md                 7 组提示词样本 / prompt samples
prompts/prompt-template.md            填空模板 / fill-in template
examples/                             示例图 / showcase images
```

---

## 中文

把「岩井俊二怎么拍人」拆成 AI 能执行的规则。**一张人物图 + 一张场景图 + 一句你自己的话**，就能稳定出片。

### 三步

1. **装** —— 文件夹放进 `~/.claude/skills/iwai-shunji-cinematic-shot-skill/`（Claude Code）或 `~/.workbuddy/skills/…`（WorkBuddy）。也可直接把 `SKILL.md` 贴进系统提示词。
2. **给** —— 人物图锁身份、发型、服装；场景图只取氛围、时间、色彩、一两个地标；你自己那句话决定这一张发生什么。
3. **说** —— 用人话讲一件正在发生的事，越具体越稳：

```
【人物图】+【场景图】

她刚下电车，听见身后有人叫她，
回头的一瞬间，手还扶在肩带上。傍晚，侧逆光。
```

不用写「电影感」「唯美」「8K」—— Skill 会自己补齐光线、机位、色彩、颗粒和排除项。完整填空模板见 [`prompts/prompt-template.md`](prompts/prompt-template.md)。

### 它解决什么

| 常见翻车 | 规则 |
|---|---|
| 人物太小，像空镜 | 人物主体优先，缩略图第一眼必须看到人 |
| 逆光变成剪影 | 侧逆光必须有方向，脸部要有环境反射补光 |
| 姿势僵硬、正脸微笑 | 先设一个动作事件，再决定镜头怎么抓 |
| 背景全塞进画面 | 只留 2–4 个有叙事价值的元素 |
| 塑料皮肤、玻璃眼 | 保留皮肤纹理、碎发、衣物褶皱 |
| 每张像同一次拍摄 | 身份一致，但动作、机位、光位必须变 |

### 说明

- 描述的是可观察的风格规律，用于原创创作，不复刻具体剧照、角色或镜头。
- 默认人物主体优先；需要环境叙事时，明确说一句即可覆盖。
- 内置五种基调：A 冷梦核 / B 柔光高调 / C 夏日海边 / D 冬日雪原 / E 暖金傍晚，详见 `SKILL.md`。
- 也适用于调色、分镜、海报与网页视觉，以及分析一张已有照片。

版本 `v1.2`，更新记录见 [CHANGELOG.md](CHANGELOG.md)。

---

## English

Executable rules for how Shunji Iwai shoots people. **One portrait + one scene photo + one line from you** — and it holds up.

### Three steps

1. **Install** — drop the folder into `~/.claude/skills/iwai-shunji-cinematic-shot-skill/` (Claude Code) or `~/.workbuddy/skills/…` (WorkBuddy). Pasting `SKILL.md` into your system prompt works too.
2. **Input** — the portrait locks identity, hair and wardrobe; the scene sets mood, time, palette and a landmark or two; your line decides what happens.
3. **Say** — describe something happening, not adjectives. The more concrete, the steadier the result.

```
[portrait] + [scene]

She has just stepped off the tram and hears someone call her name.
She turns, one hand still on the strap. Dusk, side backlight.
```

Skip "cinematic", "dreamy", "8K" — the skill fills in light, lens, palette, grain and negatives. Full fill-in template: [`prompts/prompt-template.md`](prompts/prompt-template.md).

### What it fixes

| Common failure | Rule |
|---|---|
| Subject shrinks into a dot | Subject first — visible even as a thumbnail |
| Backlight turns into a silhouette | Directional rim light, face still readable |
| Stiff pose, default smile | Design an action event, then the camera |
| Everything crammed into frame | Keep 2–4 narratively useful elements |
| Plastic skin, glassy eyes | Keep skin texture, flyaway hair, wrinkles |
| Same shoot every time | Same identity, new action and angle |

### Notes

- Describes observable style patterns for original work; no specific still, character or shot is replicated.
- Subject-first is the default; say so explicitly to switch to environment-led framing.
- Five built-in moods: A cold dreamcore / B soft high-key / C summer seaside / D winter snowfield / E warm golden dusk. See `SKILL.md`.
- Also works for color grading, storyboards, poster and web visuals, and analyzing an existing photo.

Version `v1.2` — see [CHANGELOG.md](CHANGELOG.md).

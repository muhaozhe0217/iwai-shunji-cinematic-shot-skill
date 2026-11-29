# 岩井俊二电影感镜头 Skill · Iwai Shunji Cinematic Shot Skill

`v1.2` · `SKILL.md` 格式 · 适配 Claude Code / WorkBuddy

[中文](#中文) ｜ [English](#english)

---

## 中文

把「岩井俊二怎么拍人」拆成 AI 能执行的规则。**一张人物图 + 一张场景图 + 一句你自己的话**，就能稳定出片。

### 效果

| 傍晚 · 海边铁路 · 侧逆光回望 | 正午 · 跨海大桥 · 迎风 |
|---|---|
| <img src="examples/01-seaside-railway-sunset.jpg" width="100%"> | <img src="examples/02-seaside-railway-noon.jpg" width="100%"> |

同一人物、两个场景：角色不飘，光线不假，每张都不像复制粘贴。

> 以上为 AI 生成示意图，用于展示风格与工作流，不涉及任何具体影片的剧照、角色或镜头复刻。

### 三步

**一、装**

文件夹放进 `~/.claude/skills/iwai-shunji-cinematic-shot-skill/`（Claude Code）或 `~/.workbuddy/skills/`（WorkBuddy）。也可以直接把 `SKILL.md` 的内容贴进系统提示词，一样能用。

**二、给**

- **人物图**：锁住身份、发型、服装、年龄感。一张清晰的正面或四分之三侧就够，不用给多个角度。
- **场景图**：只取氛围、时间、色彩、一两个地标。不要给已经有人物的图，那会让人物被复刻。
- **你自己的一句话**：决定这一张发生什么。谁、在哪、正在做什么、什么时间。

**三、说**

用人话讲一件正在发生的事，越具体越稳：

```
【人物图】+【场景图】

她刚下电车，听见身后有人叫她，
回头的一瞬间，手还扶在肩带上。傍晚，侧逆光。
```

不用写「电影感」「唯美」「8K」—— Skill 会自己补齐光线、机位、色彩、颗粒和排除项。更精细的填空模板见 [`prompts/prompt-template.md`](prompts/prompt-template.md)。

### 它解决什么

| 常见翻车 | 这个 Skill 的规则 |
|---|---|
| 人物太小，像空镜 | 人物主体优先，缩略图第一眼必须看到人 |
| 逆光变成剪影 | 侧逆光必须有方向，脸部要有环境反射补光 |
| 姿势僵硬、正脸微笑 | 先设一个动作事件，再决定镜头怎么抓 |
| 背景全塞进画面 | 只留 2–4 个有叙事价值的元素 |
| 塑料皮肤、玻璃眼 | 保留皮肤纹理、碎发、衣物褶皱 |
| 每张像同一次拍摄 | 身份一致，但动作、机位、光位必须变 |

### 文件结构

```
SKILL.md                              主指令：风格总则、优先级、提示词工作流、质量复核
references/
  character-realism-and-subject.md    人物真实感、动作因果链、主体比例    ⭐ 先读
  prompt-debugging.md                 有效/无效写法对照、故障定位表        ⭐ 先读
  color-grading.md                    分区调色：高光、暗部、肤色、绿色、红色
  composition-and-camera.md           机位、景别、构图、手持感
  scene-recipes.md                    海边、雪原、教室、天台等场景配方
  training-samples.md                 7 组叙事式提示词样本
prompts/
  prompt-template.md                  填空式提示词模板
examples/                             生成效果示例图
```

### 说明

- 本 Skill 描述的是可观察的风格规律，用于原创创作与学习，不复刻具体影片的剧照、角色或镜头。
- 默认「人物主体优先」；需要环境叙事时，明确说一句即可覆盖。
- 内置五种基调：A 冷梦核 / B 柔光高调 / C 夏日海边 / D 冬日雪原 / E 暖金傍晚，详见 `SKILL.md`。
- 也适用于调色、分镜、海报与网页视觉，以及分析一张已有照片。
- 生成结果受具体模型影响，Skill 提供的是稳定下界，不是上限。

版本 `v1.2`，更新记录见 [CHANGELOG.md](CHANGELOG.md)。

---

## English

Executable rules for how Shunji Iwai shoots people. **One portrait + one scene photo + one line from you** — and it holds up.

### Showcase

| Dusk · seaside railway · backlit glance | Noon · sea bridge · headwind |
|---|---|
| <img src="examples/01-seaside-railway-sunset.jpg" width="100%"> | <img src="examples/02-seaside-railway-noon.jpg" width="100%"> |

Same person, two scenes — consistent character, believable light, no copy-paste look.

> AI-generated, illustrating style and workflow only. No specific still, character or shot is replicated.

### Three steps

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

### What it fixes

| Common failure | The rule that fixes it |
|---|---|
| Subject shrinks into a dot | Subject first — visible even as a thumbnail |
| Backlight turns into a silhouette | Directional rim light, face still readable |
| Stiff pose, default smile | Design an action event, then the camera |
| Everything crammed into frame | Keep 2–4 narratively useful elements |
| Plastic skin, glassy eyes | Keep skin texture, flyaway hair, clothing wrinkles |
| Every image looks like the same shoot | Same identity, but action, angle and light must change |

### Files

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

### Notes

- Describes observable style patterns for original work and study. No specific film still, character or shot is replicated.
- "Subject first" is the default; say so explicitly to switch to environment-led framing.
- Five built-in moods: A cold dreamcore · B soft high-key · C summer seaside · D winter snowfield · E warm golden dusk. See `SKILL.md`.
- Also useful for color grading, storyboards, poster and web visuals, and analyzing an existing photograph.
- Output depends on the model you use. The skill sets a reliable floor, not a ceiling.

Version `v1.2` — see [CHANGELOG.md](CHANGELOG.md).

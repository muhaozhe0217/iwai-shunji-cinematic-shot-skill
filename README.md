# 岩井俊二电影感镜头 Skill · Iwai Shunji Cinematic Shot Skill

把「岩井俊二怎么拍人」拆成 AI 能执行的规则。
**一张人物图 + 一张场景图 + 一句你自己的话**，就能稳定出片。

Executable rules for how Shunji Iwai shoots people.
**One portrait + one scene photo + one line from you** — and it holds up.

`v1.2` · `SKILL.md` · Claude Code / WorkBuddy / any SKILL-capable agent · 中文 / English

**关键词 Keywords**：岩井俊二 ｜ 岩井美学 ｜ 电影感镜头 ｜ 日系青春 ｜ 逆光人像 ｜ 低饱和青蓝 ｜ 胶片颗粒 ｜ 角色一致性 ｜ AI 生图提示词 ｜ cinematic shot ｜ iwai shunji aesthetic

---

## 效果 / Showcase

| 傍晚 · 海边铁路 · 侧逆光回望<br>Dusk · seaside railway · backlit glance | 正午 · 跨海大桥 · 迎风<br>Noon · sea bridge · headwind |
|---|---|
| <img src="examples/01-seaside-railway-sunset.jpg" width="100%"> | <img src="examples/02-seaside-railway-noon.jpg" width="100%"> |

同一人物、两个场景：角色不飘，光线不假，每张都不像复制粘贴。
Same person, two scenes — consistent character, believable light, no copy-paste look.

> AI 生成示意图，用于展示风格与工作流，不涉及任何具体影片的剧照、角色或镜头复刻。
> AI-generated, illustrating style and workflow only — no specific still, character or shot is replicated.

---

## 三步 / Three steps

| 步骤 Step | 做什么 What |
|---|---|
| **1 装 / Install** | 文件夹放进 `~/.claude/skills/iwai-shunji-cinematic-shot-skill/`（Claude Code）或 `~/.workbuddy/skills/…`（WorkBuddy）。也可直接把 `SKILL.md` 贴进系统提示词。<br>Drop the folder into your skills directory, or paste `SKILL.md` into your system prompt. |
| **2 给 / Input** | **人物图**锁身份、发型、服装；**场景图**只取氛围、时间、色彩、一两个地标；**一句话**决定这一张发生什么。<br>Portrait locks identity · scene sets mood, time, palette, a landmark or two · your line decides what happens. |
| **3 说 / Say** | 用人话讲一件正在发生的事，越具体越稳。<br>Describe something happening — not adjectives. |

```
【人物图】+【场景图】

她刚下电车，听见身后有人叫她，
回头的一瞬间，手还扶在肩带上。傍晚，侧逆光。
```

不用写「电影感」「唯美」「8K」—— Skill 会自己补齐光线、机位、色彩、颗粒和排除项。
Skip "cinematic", "dreamy", "8K" — the skill fills in light, lens, palette, grain and negatives.
完整填空模板见 [`prompts/prompt-template.md`](prompts/prompt-template.md)。

---

## 它解决什么 / What it fixes

| 常见翻车 / Common failure | 规则 / Rule |
|---|---|
| 人物太小，像空镜 / Subject shrinks into a dot | 人物主体优先，缩略图第一眼必须看到人 / Subject first — visible even as a thumbnail |
| 逆光变剪影 / Backlight turns into silhouette | 侧逆光必须有方向，脸部有环境反射补光 / Directional rim light, face still readable |
| 姿势僵硬、正脸微笑 / Stiff pose, default smile | 先设动作事件，再决定镜头怎么抓 / Design an action event, then the camera |
| 背景全塞进画面 / Everything crammed in | 只留 2–4 个有叙事价值的元素 / Keep 2–4 narratively useful elements |
| 塑料皮肤、玻璃眼 / Plastic skin, glassy eyes | 保留皮肤纹理、碎发、衣物褶皱 / Keep skin texture, flyaway hair, wrinkles |
| 每张像同一次拍摄 / Same shoot every time | 身份一致，但动作、机位、光位必变 / Same identity, new action and angle |

---

## 目录 / Structure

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

⭐ 先读这两个，其余按需查。/ Start with the two starred files.

---

## 说明 / Notes

- 描述可观察的风格规律，用于原创创作，不复刻具体剧照、角色或镜头。
  Describes observable style patterns for original work; no specific still, character or shot is replicated.
- 默认人物主体优先；需要环境叙事时明确说一句即可覆盖。
  Subject-first is the default; say so explicitly to switch to environment-led framing.
- 内置五种基调：A 冷梦核 / B 柔光高调 / C 夏日海边 / D 冬日雪原 / E 暖金傍晚，详见 `SKILL.md`。
  Five built-in moods (A–E), see `SKILL.md`.
- 也适用于调色、分镜、海报网页视觉，以及分析一张已有照片。
  Also works for grading, storyboards, poster/web visuals, and analyzing an existing photo.

版本 Version `v1.2` — 见 [CHANGELOG.md](CHANGELOG.md)

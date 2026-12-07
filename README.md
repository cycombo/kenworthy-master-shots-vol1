# kenworthy-master-shots-vol1

Agent skill generated from *《大师镜头（第一卷）：低成本拍大片的100个高级技巧》* by Christopher Kenworthy (translated by 魏俊彦) with [book-to-skill](https://github.com/virgiliojr94/book-to-skill).

A camera-direction playbook: given a scene description (a fight, a chase, an entrance, suspense, a reveal, a scare, a car scene, dialogue, an argument, an intimate scene), it selects 2–3 of the book's 100 numbered techniques and outputs an executable shot plan — lens, camera position and height, camera movement, actor blocking and timing, editing/safety notes, and reference films.

> The content of this skill is synthesized summaries and structured extraction, not the book text. Film titles are referenced for illustration only.

## Install

```
npx skills add https://github.com/cycombo/kenworthy-master-shots-vol1 --skill kenworthy-master-shots-vol1
```

Or clone into your agent's skills directory:

```
git clone https://github.com/cycombo/kenworthy-master-shots-vol1.git ~/.workbuddy/skills/kenworthy-master-shots-vol1
```

## Files

| File | Contents |
|---|---|
| `SKILL.md` | Entry point: workflow, core principles, scene → technique lookup, chapter and topic indexes |
| `techniques.md` | All 100 techniques: number → purpose → lens / position / movement |
| `chapters/ch01–ch12` | Per-technique operating steps, key concepts, anti-patterns, a worked example from the book's reference films |
| `glossary.md` | Key terms |
| `patterns.md` | 12 cross-chapter shooting patterns |
| `cheatsheet.md` | Decision tables for lens, camera height, movement vs. stillness, thresholds |

## Usage

- Describe a scene: "两个人在门口争执，一方想进一方不让，设计镜头"
- Ask for a technique: `4.9`
- Ask for a chapter: `ch07`

## Scope

Scene-level camera design only. The source book's stills and overhead diagrams were not read; blocking is reconstructed from the text, so rehearse complex setups before shooting.

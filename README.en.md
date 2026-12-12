# Life Designer

[繁體中文](README.md) · [简体中文](README.zh-Hans.md) · English · [日本語](README.ja.md)

An Agent Skill for exploring what to do with the next few years of your life. It starts with the life you lead today, asks one question at a time, and helps you sort through your constraints and options. Together you sketch three distinct five-year paths and turn them into a **Personal Life Design Blueprint**.

## Which skill fits your situation?

| Dimension | Life Designer | [Life Meaning Designer](https://github.com/junhao-ye/life-meaning-designer/blob/main/README.en.md) |
| --- | --- | --- |
| When to use it | You want to change direction, compare possible ways to live, or decide what to test next. | You want to notice what already feels meaningful and make room for more of it in your current life. |
| Where the interview starts | Assess health, work, play, and love, then identify the difficulty you most want to address. | Look back at the past week and talk through a small moment that still stays with you. |
| What you explore | Separate current constraints from problems you can design for. Look at what work and life mean to you, where you find flow, and what gives you energy. | Look for meaning in wonder, alignment with your values, flow, and relationships where you grow together. Notice when those moments are easy to miss. |
| What you take away | A *Personal Life Design Blueprint* with three five-year Odyssey Plans and questions to test for each. The Chinese edition runs 8,000–12,000 characters. | A *Personal Meaning Design Handbook* with everyday sources of meaning, a values compass, questions to live with, and relationships for growing together. The Chinese edition runs 5,000–7,000 characters. |
| Next step | Take one small step this week, such as interviewing someone with relevant experience or arranging a hands-on trial lasting a day to a week. | Create one or two meaningful moments this month and try one to three exercises you can adapt to daily life. |

If your request could fit either skill, the assistant asks one question about what you want to explore before starting the interview.

## Quick start

1. Paste this command into a Codex chat to install the skill from GitHub.

   ```text
   $skill-installer --repo junhao-ye/life-designer --ref main --path . --name life-designer --method download
   ```

2. Enter `$life-designer` in Codex. You can specify the language of the interview and blueprint in the same message.
3. Start by rating health, work, play, and love. Allow about 30–45 minutes and return to the same chat if you want to take a break.

The blueprint maps what matters to you and what gives you energy. It includes three Odyssey Plans and small ways to test their assumptions, such as an interview, a short hands-on experience, or a first step you can take this week.

Choose English, Traditional Chinese, Simplified Chinese, or Japanese. The opening, questions, progress markers, and deliverables use your chosen language. You can switch languages and pick up where you left off.

Each prototype spells out what to learn, what to try, what to notice, and how to decide whether to continue, adjust, or pause.

## One-page version

At the start or partway through, say “I only have ten minutes” or “Give me the one-page version now.” It captures what you know, what to clarify, one next step, and where to pick up.

## Documentation

- [Usage guide](docs/usage.en.md)
- [Dialogue and blueprint examples in Traditional Chinese](references/dialogue-examples.md)
- [Skill instructions in Traditional Chinese](SKILL.md)

The skill draws on Bill Burnett and Dave Evans’s *Designing Your Life* and their life design teaching at Stanford. [Source notes](SOURCES.md)

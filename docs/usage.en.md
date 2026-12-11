# Life Designer usage guide

[README](../README.en.md) · [繁體中文](usage.zh-Hant.md) · [简体中文](usage.zh-Hans.md) · English · [日本語](usage.ja.md)

## Install the skill

1. On GitHub, choose **Code → Download ZIP** and extract the archive, or clone the repository with Git.
2. Create a folder named `life-designer` inside `~/.agents/skills/` in your home directory. To use it in just one Codex project, place it in that project's `.agents/skills/life-designer/`. If the skill is already installed, update its existing folder.
3. Copy `SKILL.md` and the `references/` folder into it. Keep `SKILL.md` beside `references/`, with `dialogue-examples.md` inside `references/`. For another Agent Skills client, follow its instructions for locating skills. [Codex skill locations](https://learn.chatgpt.com/docs/build-skills)

## When to use it

Use Life Designer when you want to compare directions for your future, understand the constraints you face, or find a low-cost first step. If your request could fit either skill, the assistant asks one question about what you want to explore before starting the interview.

## Begin the interview

Enter the skill name in a Codex chat. You can request a language in the same message.

```text
$life-designer Help me explore several directions for the next few years. Interview me one question at a time and write the blueprint in English.
```

The opening question asks you to give health, work, play, and love a score from 0 to 10. Start with how they feel today. The assistant will follow up on one score or example. Allow about 30–45 minutes. You can pause and resume in the same chat by saying “Let’s pick up where we stopped.”

## Four stages of the interview

The assistant asks one question per turn, with six to nine main questions and short follow-ups when details matter.

| Stage | What you explore |
| --- | --- |
| 1. You are here | Your four scores, the difficulty you want to address, and the difference between a current constraint and something you can change or test. |
| 2. Your compass | Why you work, what you want from life, and where those views reinforce each other or pull in different directions. |
| 3. Wayfinding | When you lose track of time, what gives you energy, and what wears you out even if you do it well. |
| 4. Let go and design three paths | What a plan you feel stuck on was meant to give you, and three genuinely different five-year paths. |

The first stage may include an optional exercise imagining an ordinary future day if things stay as they are. The assistant will ask before starting. You can say “I’d like to skip that exercise.”

The three paths begin with your current direction, a different direction if the first becomes unavailable, and a life you want to try when you set aside money and other people’s expectations for a moment. Describe ordinary work and personal life in each. The assistant helps you identify a starting point you can test.

## Wrap up early and pick up later

At the start or partway through, say “I only have ten minutes” or “Give me the one-page version from what we have so far.” If you want to wrap up now, the assistant uses what you have shared. If you have time to answer and one missing detail would change the next step, the assistant asks about that first.

The one-page version covers what you know, what to clarify, one next step, and where to pick up.

In the same chat, say “Let’s pick up from the one-page version.” In a new chat, paste the one-page version and ask to continue. The assistant starts with the next question in the summary.

## Use the blueprint

The Chinese-language blueprint is 8,000–12,000 characters. It covers your starting point, the problem you can design for, your compass, and your energy map before presenting three complete Odyssey Plans.

- **Compare the paths.** Each plan includes a five-year timeline, two or three questions to test, and a review of resources, appeal, confidence, and coherence with what you value.
- **Take a small step.** Use a conversation with someone who has firsthand experience or a hands-on trial lasting one day to a week. An interview can begin by asking someone to walk you through an ordinary working day.
- **Develop a prototype if you have a preference.** The blueprint adds one question for the quarter, something you can make within a month, small daily actions, and a boundary you want to keep.

Use the phone prompt in the blueprint to pause at different points in the day and notice what kind of life your habits are leading toward. Bring what you learn back to the same chat to revise a plan.

## If the skill is missing

Check that the folder is named `life-designer` and that `SKILL.md` is directly inside it. Reopen Codex if the skill still doesn’t appear. [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills)

# Course Coach

A Claude skill that turns Claude into a personal tutor for a 100-lesson course on using Claude, one lesson at a time, built around **your own project**.

Instead of reading generic examples, you pick something you actually care about (a YouTube channel, a small business, schoolwork, a hobby, your job), and every example and exercise in the course is based on it.

## What it does

- **Teaches one lesson at a time:** a short explanation, an example from your project, a small exercise for you, feedback on your answer and a 3-question quiz
- **Keeps a Progress Note:** your project, the last completed lesson, skipped lessons and weak topics
- **Checks your level** at the start of each module, so you can skip what you already know
- **Runs a review lesson** after every 5 lessons, focusing on your weak topics
- **Builds a Prompt Notebook** that collects your best prompts as you go
- **Has a quick mode** for busy days: say "quick lesson"
- **Connects each lesson to a real Claude feature**, such as Projects, skills, artifacts, memory or connectors
- **Speaks your language:** lessons are given in whatever language you write in
- **Works on mobile:** lessons are short enough to read on a phone, and steps that need a computer are marked

## Curriculum

There are 10 modules with 10 lessons each:

1. Getting Started
2. Prompt Writing
3. Content
4. Skills
5. Collaboration
6. Integrations
7. Automation
8. Claude Code
9. Scenarios
10. Advanced User

The full list of lessons is in `SKILL.md`.

## Installation

**Claude apps (web, desktop, mobile):** Download the `course-coach` folder as a ZIP and add it as a custom skill. For current steps, see [Claude Help Center](https://support.claude.com).

**Claude Code:** Copy the folder to `~/.claude/skills/course-coach/`.

## Usage

Start a new chat and say:

```
Lesson 1.1
```

In the first lesson, the coach asks you to choose a project. After that you can say:

- `next lesson` to continue where you left off
- `quick lesson` for a short version
- `Lesson 4.3` to jump to a specific lesson

**Tip:** Run the course inside a Claude Project, so your Progress Note and Prompt Notebook stay in one place.

## Credits

The curriculum is adapted from the "Complete Claude Course" infographic by Jobescape.

This is an unofficial, community-made skill. It is not affiliated with or endorsed by Anthropic.

## Extra resources

- [Anthropic Academy](https://academy.claude.com)
- [Prompt engineering guide](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview)

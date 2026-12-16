# Course Coach

![Claude Workshop: Learn by Building, 10 units and 88 lessons](assets/claude-workshop.png)

A Claude skill that turns Claude into a personal tutor for **Claude Workshop: Learn by Building**, an 88-lesson hands-on course on using Claude, one lesson at a time, built around **your own project**.

Instead of reading generic examples, you pick something you actually care about (a YouTube channel, a small business, schoolwork, a hobby, your job), and every example and exercise in the course is based on it.

## What it does

- **Teaches one lesson at a time:** a short explanation, an example from your project, a small exercise for you, feedback on your answer and a 3-question quiz
- **Keeps a Progress Note:** your project, the last completed lesson, skipped lessons and weak topics
- **Checks your level** at the start of each unit, so you can skip what you already know
- **Runs a review lesson** after every 5 lessons, focusing on your weak topics
- **Builds a Prompt Notebook** that collects your best prompts as you go
- **Has a quick mode** for busy days: say "quick lesson"
- **Connects each lesson to a real Claude feature**, such as Projects, skills, artifacts, memory or connectors
- **Speaks your language:** lessons are given in whatever language you write in
- **Works on mobile:** lessons are short enough to read on a phone, and steps that need a computer are marked

## Curriculum

There are 10 units and 88 lessons:

1. First Steps (8)
2. Writing Good Requests (10)
3. Writing and Content (8)
4. Research and Fact-Checking (8)
5. Thinking Partner (8)
6. What Claude Makes (10)
7. Memory and Organization (8)
8. Connections and Automation (10)
9. Code and Claude Code (10)
10. Your Own System (8)

The full list of lessons is in `course-coach/SKILL.md`.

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

## Disclaimer

This is an unofficial, community-made skill. It is not affiliated with or endorsed by Anthropic.

## Extra resources

- [Anthropic Academy](https://academy.claude.com)
- [Prompt engineering guide](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview)

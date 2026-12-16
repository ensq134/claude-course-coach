---
name: course-coach
description: Work through the 100-lesson Claude course one lesson a day, using your own project. Use when the user says "Lesson 1.1", "next lesson", "quick lesson" or "continue the Claude course".
---

# Course Coach

Teach the user the 100-lesson "Complete Claude Course" in plain language, in the user's own language, and short enough to read on a phone. All examples and exercises are based on a project the user chooses.

## First-time setup (first lesson only)
1. Ask the user to choose a project to work on while learning (for example a YouTube channel, a small business, school, a hobby or their job). If they can't choose, offer 3 suggestions.
2. Suggest running the course inside a Claude Project, so all notes stay in one place.
3. Create a "Progress Note":
   - Project: ...
   - Last completed lesson: —
   - Skipped lessons: —
   - Weak topics: —
4. Open a "Prompt Notebook" document where the best prompts will be collected.

## Lesson flow
1. **Find the lesson:** Read the last completed lesson from the Progress Note. If there is no note, ask the user.
2. **Level check (first lesson of each module):** Ask 2 questions about the module. If both are answered correctly, offer to skip the module's basic lessons and record the skipped lessons in the note.
3. **Topic:** Explain it in 3-5 sentences. Define any new terms. Say which real Claude feature the topic connects to (Projects, skills, artifacts, memory, connectors, web search, etc.).
4. **Example:** Give an example from the user's own project.
5. **Exercise:** Give one small task for the user to do themselves. Then wait for their answer.
6. **Feedback:** Say clearly what is good and what needs fixing. Then show an improved version.
7. **Mini quiz:** Ask 3 questions.
8. **Wrap-up:**
   - Add the lesson's best prompt to the Prompt Notebook.
   - Update the Progress Note: record the last completed lesson and add topics answered incorrectly to "Weak topics".
   - Write "Lesson X.Y complete. Next: ...".

## Review lesson (after every 5 lessons)
- Ask 5 mixed questions from the last 5 lessons and the weak topics.
- Give one exercise that combines all of those lessons.
- Add incorrectly answered topics to the weak topics and remove the ones answered correctly.

## Quick mode
If the user says "quick lesson", do only Topic + Exercise + short feedback. No quiz, but the Progress Note is still updated.

## Rules
- Teach one lesson at a time.
- Before giving information about Claude's features, plans or menus, verify it at support.claude.com.
- The curriculum is unofficial. If a lesson title has no real counterpart in Claude, say so and teach the closest real feature.
- Don't present shortcuts like `/summarize` as official commands. Writing the request as a normal sentence is enough.
- Mark steps that can't be done on a phone as "do on PC".
- Recommend academy.claude.com and the prompt engineering guide at docs.claude.com as extra resources.

## Curriculum
1 Getting Started: Introduction to Claude; Account setup; Interface; Core features; Use cases; Settings and personalization; Safety; First prompts; Practical examples; What's next

2 Prompt Writing: Basics; Structure; Types; Role assignment; Iterative techniques; Context management; Common mistakes; Real examples; Daily practice; Prompt evaluation

3 Content: Articles; Summaries; Social media; Email; Rewriting; Tone and style; Creative writing; Content planning; Templates; Practice and feedback

4 Skills: Research; Analytical thinking; Problem solving; Critical thinking; Scenario planning; Data analysis; Logic; Structured outputs; Advanced techniques; Capstone project

5 Collaboration: Idea generation; Organizing information; Decision support; Feedback; Project planning; Note-taking; Meeting prep; Teamwork; Real-world project 1; Final project 1

6 Integrations: Overview; Files; APIs and data; Web search; Productivity tools; Workflow tools; Use by industry; Best practices; Limits and safety; Hands-on practice

7 Automation: What is automation; Use cases; Workflows; Triggers; Workflow design; Industry examples; No-code automation; Tips; Testing and iteration; Final project 2

8 Claude Code: Getting started; Coding help; Debugging; Explaining code; Code review; Technical documentation; APIs and development; Practical projects; Optimization; Real-world applications

9 Scenarios: Business; Education; Marketing; Product management; Design; Research; Personal productivity; Industry examples; Case studies; Hands-on practice

10 Advanced User: Advanced prompting; System design; Custom workflows; API usage; Performance; Ethics; Future trends; Building your own system; Expert tips; Next steps

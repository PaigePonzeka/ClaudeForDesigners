# Claude Code for Designers

A workshop and training resource for introducing designers and non-technical team members to Claude Code — Anthropic's AI coding assistant.

Created for the **Yext Design Team · March 2026**.

---

## What This Is

This project is a self-contained set of workshop materials designed to show designers how to use Claude Code to build real things — without needing a traditional engineering background.

The core idea: Claude Code isn't just an autocomplete tool. It's a collaborator that can plan, build, and iterate on a project with you. But it needs direction. These materials teach a structured workflow — **Plan → Execute → Review** — that keeps you in control while Claude handles the implementation.

---

## Who It's For

- Designers who want to prototype or build things without a dedicated engineer
- Non-technical team members curious about what AI-assisted development actually feels like in practice
- Anyone exploring how Markdown, planning files, and structured prompts can replace ad-hoc chat-based AI use

No coding background required to follow along with the demo. The workshop starts from a blank folder.

---

## Project Files

| File | Purpose |
|---|---|
| `index.html` | Full training reference guide — workflow, CLAUDE.md, planning files, prompt recipes, common pitfalls, and a hands-on exercise |
| `slides.html` | 22-slide concept deck — used during the workshop introduction to present core ideas |
| `demo-guide.html` | 14-slide live demo walkthrough — shown to the audience during the 20-minute demo (Create → Plan → Build → Commit → Share) |
| `demo-instructions.md` | Instructor-only script — step-by-step presenter guide with prompts to type, talking points, and recovery prompts |
| `styles.css` | Shared design system — CSS custom properties (color tokens, typography, layout) used across all HTML files |

---

## Workshop Structure

The session runs approximately **60 minutes**:

1. **Concept introduction** (~15 min) — `slides.html` — What is Claude Code, how it differs from Lovable/v0/Figma AI, and the Plan → Execute → Review workflow
2. **Live demo** (~20 min) — `demo-guide.html` + `demo-instructions.md` — The presenter builds a portfolio site from scratch in four stages
3. **Hands-on exercise** (~20 min) — Attendees follow along using the Claude App, building their own project
4. **Q&A and debrief** (~5 min) — Discussion prompts in the training guide

> **Stages 1 and 2 are the core.** Stages 3 (GitHub) and 4 (sharing) can be skipped if time is short.

---

## Key Concepts Covered

- **CLAUDE.md** — A Markdown file that gives Claude persistent context across sessions. Equivalent to onboarding a new team member.
- **plan.md** — An implementation blueprint Claude writes before touching any code. You review and approve it like a design brief.
- **progress.md** — A decision log Claude maintains throughout a project. Enables session handoffs and team collaboration.
- **Checkpoint workflow** — Claude pauses after each task and waits for your review. You're never a passive observer.

---

## Design System

All HTML files share a common design language defined in `styles.css`:

- **Bluebell** — primary brand color, used in `index.html` and `slides.html`
- **Lagoon** — accent color, used in `demo-guide.html` to visually distinguish the demo materials
- **Amber** — emphasis and callout blocks
- Typography uses system fonts (`-apple-system`, `Segoe UI`) with a monospace stack for code blocks

---

## Yext-Specific Notes

- GitHub accounts can be added to the **Yext Organization** — contact the Desktop Team to request access
- Hosting guidance for team tools is in progress — reach out to **Joe** before deploying anything that touches Yext systems, proprietary software, or sensitive client data

---

*Prepared for the Yext Design Team · March 2026*

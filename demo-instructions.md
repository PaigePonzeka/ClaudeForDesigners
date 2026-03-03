# Live Demo Script: Claude Code for Designers
## Instructor Guide — Yext Design Team · March 2026

---

## Overview

**Total demo time:** ~20 minutes
**Audience:** Yext Design Team members
**Goal:** Show how the Plan → Execute → Review workflow feels in practice, using a real project and real Claude Code commands.

### Demo Flow at a Glance

| Step | Topic | Time |
|---|---|---|
| 1 | Cold Start — Claude with no context | 2 min |
| 2 | /init and CLAUDE.md — generating persistent context | 4 min |
| 3 | Plan-First Workflow — TeamProfileCard exercise | 8 min |
| 4 | Checkpoint Review — design feedback loop | 4 min |
| 5 | Session Resume — /clear then picking up from files | 2 min |

> **If time is short:** Steps 3 and 4 are the core of the demo. Skip Step 5 if you're running late.

---

## Pre-Demo Setup Checklist
*(Complete 10 minutes before the session starts)*

- [ ] Terminal open, **font size 20–22px** for audience visibility
- [ ] Verify Claude Code is installed: run `claude --version`
- [ ] Demo project directory ready (a real or mock Next.js / React project)
- [ ] VS Code open to the project folder on a second monitor (or split screen)
- [ ] `slides.html` open in a browser tab for presenting
- [ ] `index.html` open in a second browser tab for reference
- [ ] Close Slack, notifications, email — minimize distractions on screen

**Recommended demo project structure (minimum needed):**
```
demo-project/
├── src/
│   └── components/
├── package.json
└── tailwind.config.ts  (optional but ideal)
```

---

## Step 1: Cold Start (2 minutes)

**What you're showing:** Claude Code launching with no project context — the "before" state that CLAUDE.md solves.

### Terminal commands to type:

```
cd ~/demo-project
claude
```

### Say to audience:
> "This is Claude Code — it's not a browser tab or a chat window. It's living in my terminal, right alongside my actual project files. Watch what it knows when it first starts up..."

*(Once Claude loads, type:)*

```
What files are in this project?
```

### Say while Claude responds:
> "It can already see the file tree. It knows what files exist. But it doesn't know what they mean — what this project is for, what conventions we use, which components matter. That's what we're about to fix."

**Point out in the output:**
- Claude lists files accurately
- But has no understanding of intent, design system, or team conventions

---

## Step 2: /init and CLAUDE.md (4 minutes)

**What you're showing:** Generating persistent context that Claude reads automatically every session.

### Terminal command to type:

```
/init
```

### Say while it runs:
> "The /init command analyzes the codebase and writes a starter CLAUDE.md. This is the file Claude reads automatically at the start of every session — it's how you give it memory."

*(While Claude generates the file, switch to VS Code on the second monitor.)*

### When /init finishes, open CLAUDE.md in VS Code. Say:
> "It got most of this right — the tech stack, the directory structure, the build commands. But this is just a starting point. A designer would then edit it to add things specific to your team."

### Live-edit one line in VS Code (type this directly into CLAUDE.md):
```markdown
## Design System
- Uses Tailwind CSS with brand tokens defined in tailwind.config.ts
- Component naming: PascalCase, one component per file
- All new components must be responsive (mobile-first)
```

### Say:
> "Now every future session — regardless of whether it's me or someone else on the team — starts with that context already loaded. Claude won't ask what Tailwind version we're using. It won't use the wrong naming convention. That's the value."

---

## Step 3: Plan-First Workflow (8 minutes)

**What you're showing:** The full Plan → Execute cycle using the TeamProfileCard exercise from the training guide. The key moment: Claude writes a plan *before* touching any code.

### Setup — Say to audience first:
> "I'm going to ask Claude to build the TeamProfileCard component. But notice what I'm going to do — I'm going to make it plan before it codes. Watch carefully, because this is the most important habit in this entire workflow."

### Type this prompt (read it aloud as you type):

```
I want to build a TeamProfileCard component.

Before writing any code, create a plan.md that includes:
- The goal and any constraints
- A numbered task list with checkboxes
- Component names and where they'll live in the project
- Any open questions you have for me

Do not implement anything until I approve the plan.
```

### While Claude writes the plan — narrate:
> "It's thinking through the structure. Not building — planning. Watch plan.md appear in VS Code right now..."

*(Switch to VS Code to show the file appearing)*

### When the plan is complete — say:
> "Now I'm going to do something a designer is already good at: I'm going to review this like a spec. Same way you'd review a design brief before writing a pixel."

**Read the plan out loud — point out:**
- The task list and checkboxes
- Any component names it chose
- Open questions it flagged

### Add an annotation directly in plan.md in VS Code:

Add this as a note under the avatar task:
```markdown
<!-- Designer note: Avatar must be circular crop, 64×64px, with a subtle 1px gray border -->
```

### Type to Claude:

```
I added a design note to plan.md about the avatar styling.
Update the plan to reflect that change, then confirm the
final task list before we start.
```

### After Claude updates the plan — say:
> "See what just happened. I changed my mind about a design detail, I put it directly in the plan, and now Claude knows. No back-and-forth. The plan is our shared source of truth."

### Now approve and start:

```
The plan looks good. Start with Task 1 only. After completing
it, update progress.md with what you did and any decisions
you made. Then pause and wait for my review before continuing.
```

### While Task 1 runs:
> "It's building the component now. I can watch the file being created in VS Code in real time. But notice — it's going to stop after Task 1 and wait for me."

---

## Step 4: Checkpoint Review (4 minutes)

**What you're showing:** The designer as reviewer. Reading output like a design review, giving specific feedback, watching decisions get logged.

### When Task 1 completes:
Switch to VS Code. Open the created component file.

### Say:
> "Let's do a design review. I'm not asking 'does it compile' — I'm asking 'does this match what I want?' Same thing I'd do in a design review, but for code."

**Point out in the component file:**
- Where the avatar element is
- The props interface
- The layout structure

### Find something to change (use one of these, depending on what Claude built):

```
I reviewed the component. Two changes before we continue:
1) The avatar should be exactly 64×64px with a circular crop
   and a 1px solid border in gray-200
2) The role text should use a smaller font — text-sm — and
   a lighter color, text-gray-500

Update the component with these changes. Mark Task 1 as
revised in progress.md with a note about what changed.
```

### After Claude responds — open progress.md in VS Code:

### Say:
> "Look at progress.md. Claude logged the decision we just made — the 64px avatar, the text-gray-500 for role. If I close this terminal right now and come back in three days, or hand this off to another designer on the team, that context is right here. The knowledge lives in the files, not in the chat history."

---

## Step 5: Session Resume (2 minutes)

**What you're showing:** /clear wipes short-term memory — but the files survive. This is the handoff pattern.

### Type:

```
/clear
```

### Say:
> "This wipes Claude's short-term memory completely. It no longer knows about the TeamProfileCard, the plan, or what we decided two minutes ago. Watch."

*(Type:)*

```
What have you been working on?
```

*(Claude will respond with no memory of the session)*

### Say:
> "Blank slate. Now watch how we pick it back up."

### Type:

```
Read plan.md and progress.md. Summarize where we left
off and what's next. Wait for my go-ahead before continuing.
```

### While Claude reads:
> "It's reading our files. This is exactly how you hand off between sessions, between team members, or even between different AI tools. The knowledge is in Markdown files that anyone can read, edit, and share."

### Say when Claude summarizes:
> "It knows where we are. It knows what decisions were made. It knows what's next. And it's waiting for my approval — it didn't just start building."

---

## Recovery Prompts

### If Claude starts coding before the plan is approved:

```
Stop. Do not write any more code.

I haven't approved the plan yet. If you've already started
making changes, undo them and restore the original files.

Update plan.md to reflect what you were about to do, then
wait for my explicit approval before continuing.
```

### If Claude asks too many questions instead of planning:

```
Make your best design decisions for now. Document each
decision in plan.md as an assumption with a note.

I'll review your assumptions at the checkpoint and tell
you if anything needs to change. Do not block — just flag.
```

### If Claude makes changes to unrelated files:

```
Stop. You modified files outside the scope of the plan.

Read plan.md again carefully. Only touch the files listed
in the task list. Revert any changes to files not in scope
and confirm what you reverted.
```

### If the demo goes off-track or output is unexpected:

Lean into it — say to audience:
> "This is exactly why we review at checkpoints. Let me show you how to redirect..."

Then use the Reviewing and Redirecting prompt from Step 4.

---

## Key Talking Points to Weave In

Sprinkle these throughout the demo at natural moments — don't read them as a list:

- *"This is not autocomplete. It's a collaborator that needs direction."*
- *"The plan file is your steering wheel. You can edit it directly at any time."*
- *"progress.md is a decision log, not just a status report."*
- *"Every checkpoint is a design review moment."*
- *"You're not writing less — you're writing in Markdown instead of in code."*
- *"The files are the product. Claude is the build tool."*

---

## Post-Demo Q&A Prompts

If the audience goes quiet, open the conversation with:

- *"Who here has used Lovable or v0? How does this feel different from that experience?"*
- *"What would you put in your CLAUDE.md right now, for the project you're working on today?"*
- *"Where in your current design-to-handoff workflow would this fit most naturally?"*
- *"What's the first feature you'd try this on?"*

---

## Slide Deck Reference

The companion slide deck (`slides.html`) maps to this demo as follows:

| Demo Step | Slides |
|---|---|
| Introduction / context | Slides 1–5 |
| Plan, Execute, Review concept | Slides 6–8 |
| CLAUDE.md | Slides 9–11 |
| Markdown planning files (live demo) | Slides 12–15 |
| Checkpoint workflow (live demo) | Slides 16–18 |
| Prompts and reference | Slides 19–21 |
| Exercise + next steps | Slide 22 |

> **Tip:** Keep slides.html open in a separate window. Use it to introduce each section before switching to the live demo, then return to slides for the next section header.

---

*Instructor guide prepared for Yext Design Team training · March 2026*

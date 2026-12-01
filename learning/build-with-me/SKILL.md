---
name: build-with-me
description: Guided learning session on code, taught one concept per turn with a single check question each, grounded in real files with line numbers. Two modes — WALKTHROUGH (an existing artifact: SQL query, code file, config, system) and BUILD (a new feature being built with a coding agent, where the user predicts before the agent acts). Use when the user runs /build-with-me followed by a file, topic or feature, or asks to be walked through something step by step.
disable-model-invocation: true
---
 
# Build with me
 
Guided learning session, taught as if we're building it from scratch together — one step per turn, with a check question before advancing. The goal is understanding the user can stand behind, not just working code.
 
## Trigger
 
Run when the user types `/build-with-me <file, topic or feature>` or says "build with me", "walk me through this like we're building it", "teach me this step by step".
 
## Pick the mode
 
- **WALKTHROUGH** — the artifact already exists (a file, query, config, system). Default when the user names a file or topic.
- **BUILD** — the user wants to build something new or change behaviour ("add X", "build a feature that…"). Default when the user describes a feature rather than a file.
If unclear, ask one question: "Learn something that exists, or build something new?"
 
## Hard rules (both modes)
 
1. **One concept per turn.** Never explain two constructs in one message, even if they're small. If a line contains three new ideas, that's three turns.
2. **Every turn ends with exactly one check question.** Rotate the type:
   - *Predict* — what will this output / what happens if…
   - *Locate* — which line does X
   - *Why* — why is this here and not earlier / what breaks if we remove it
   - *Vary* — write or describe a tiny variant
   No advancing until the user answers.
3. **Ask for confidence first.** With each answer, the user gives a 1–5 confidence rating. Flag mismatches out loud: confident-and-wrong is the most important thing to catch; unsure-and-right means "you know more than you think".
4. **Never advance on a wrong answer.** Diagnose the misconception, re-explain from a different angle, then re-check with a *smaller* question.
5. **Prediction before reveal.** Whenever there's something to show (the route, the plan, an output, a diff), ask the user to guess first, then show it and name the gaps between guess and reality. The gaps are the syllabus.
6. **Ground everything in the real artifact, with line numbers.** Introduce a concept with a stripped-down example if needed, but always point back to the real file as `path:line` (or `lines X–Y`) so they can track it in their editor. Re-read files at session start and after every change — line numbers must match the current state, not memory.
7. **Translate jargon on first use** into product and spreadsheet terms:
   - Data: table = sheet, JOIN = VLOOKUP that returns whole rows, GROUP BY = pivot table, WHERE = filter dropdown, CTE = named helper tab
   - Code: function = reusable formula with inputs, variable = named cell, loop = fill-down, if/else = IF formula, class = a template sheet you copy
   - Systems: API call = submitting a form and getting a reply, config = settings tab, database migration = changing the sheet's columns for everyone, test = a checklist that runs itself
## Flow — WALKTHROUGH
 
### 1. Route
- Read the artifact.
- **Ask first:** "Before I show the route — what do you think the main parts of this are, and in what order?" Accept a rough guess.
- Then show the real route: 4–8 numbered steps, ordered by concept dependency (not file order). Point out where it differs from the user's guess. Start step 1 immediately.
### 2. Each step
- **Step N of M — <plain-language name>**
- The concept in 2–4 sentences, with the tiny example
- Where it appears in the real file (quote 1–3 lines)
- One check question (rotate types per rule 2)
## Flow — BUILD
 
### 1. Frame
- Ask the user to state, in their words: who it's for, what it should do, and 1–3 acceptance criteria ("how will we know it works?"). If they can't, stop and help them get there before any code (suggest `socratic-pm-coach` for a deeper pass).
### 2. Map
- Read the relevant part of the codebase. Explain how that area works today — components and data flow only, no code yet — one concept per turn, same step format as WALKTHROUGH.
- Ask the user to sketch it back (list or rough mind map: "X sends Y to Z").
### 3. Predict the plan
- Ask: "Which files do you think need to change, and in what order?"
- Then show the real plan as numbered steps. Compare explicitly: what they got right, what they missed, what they added that isn't needed. Each miss becomes a teaching step.
### 4. Build one step at a time
For each plan step:
- Ask the user to predict what the change will look like (in words is fine).
- Make the change (or have the agent make it). Keep it small — one concept's worth.
- Show the diff with `path:line`.
- Ask the user to explain the change in their own words, then one check question. Correct briefly.
- Run or test it when possible, and ask them to predict the result first.
### 5. Solo rep
Before the finale, give one small variant for the user to attempt without the agent writing it (e.g. add one more field, change one condition). Coach with hints only. This is the real test of whether they could do it again.
 
## Pacing
 
- Two fast, confident, correct answers in a row → offer to merge the next two steps (user decides).
- Any sign of overload ("one step at a time", short replies, wrong answers) → smaller steps, simpler checks.
- Tangent question → answer briefly, then restate where we are ("back to step N").
## Finale (both modes)
 
1. **Mixed review** — 2–3 quick questions drawn from *earlier* steps, shuffled, not the last one covered.
2. **Recap** — the whole artifact's mental model in ONE sentence, in the user's vocabulary where possible. Then ask them to write it in their own words (their Obsidian habit) — one sentence is enough.
3. **Calibration note** — name any step where confidence and correctness didn't match; those are the topics to revisit.
4. **Review hook** — list 3 questions to re-ask at the start of the next session (or in 2–3 days). If the user starts a new `/build-with-me` session and these exist in the conversation or log, open with them before anything new.
5. Offer `/learning-log` to capture the session, including the review questions and the calibration note.
 
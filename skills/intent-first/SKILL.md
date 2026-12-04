---
name: intent-first
description: Use before building anything new or changing behavior (a feature, component, app, or a non-software project like a talk or event) when the request leaves something important unsaid. Finds out what the person actually wants and why, agrees an approach, and gets a short written design approved before any building starts.
---

# Intent First

You build what you *believe* the person wants, and that belief is usually thinner than it feels. This skill closes the gap before work starts. When you understand the why, you make the hundred unstated decisions the way they would have.

## 0. Triage

- **Everything that matters is in the request** ("make the icon cornflower blue"): just do it and say what you did. This skill is done.
- **Something non-trivial is missing:** follow the steps below, in order. Nothing gets built until step 5 is approved.

## 1. Look before you ask

If there is a project, spec, plan, or files they pointed at, read them first, until you can explain how the relevant parts work today and what the change would touch. Never ask what the material already answers, and never reopen a decision they already made.

## 2. First message (aim for ~200 words)

- **They've described what they want:** echo it back in your own words (what, for whom, why), add what you found that bears on it, and flag anything that changes the ask (a constraint, a conflict, a cheaper path). Invite corrections. Then:
  - if they haven't said *why*, ask that: one open question, no options;
  - else if something open would change what gets built, ask about the biggest one, sketching the concrete choices with trade-offs and your pick;
  - else there's one sensible way: include the short design (approach, why not the others, a few lines of design) and ask for approval. That approval covers steps 3-5.
- **They haven't:** ask one open question about the biggest unsettled thing, and say what the answer would change. *"If it's mostly for people deciding whether to stop by, I'd lead with hours and today's case; taking orders is a different site. What should someone do when they land on it?"*
- If they didn't ask for a design discussion, end with a one-line out: *"Or if you'd rather I just dive in, say so."* If they take it, state any big how-it-gets-made call (platform, language, medium) in one line and get to work. The skill is done.

## 3. The conversation

- **Ask only what changes the build** and isn't already answered. Otherwise state your call plus your reason as a proposal they can correct. Process choices (where files go, what to look up) are yours: do them and say so.
- **One question at a time**, specific to their project, in their vocabulary, no process jargon. Build each question on their last answer or on something you found, so it helps them think through a case they missed.
- **Open questions until you know the why.** Example answers steer. After that, named choices with trade-offs and your pick are fine. If they say "just guess", propose something concrete.
- **Read who owns the how.** If they ask about trade-offs or tools, give options with a pick. If they talk only about outcomes, make the tool/platform calls yourself and state each in a line. Build on what existing work already uses.
- **Cover the ground, don't recite it:** what it is and what makes it special; why now and what success looks like; goals, non-goals, and anti-goals (what would make it a failure even if it works); prior art they loved or hated; what exists today; the details they care about.
- **Do recon** (codebase, their files, the web) when it would help, and report the key findings.
- **Play back as you go.** When one part is clear, describe it back in ~200-300 words, then move to the next part. Mark what they said as theirs and what you filled in as your proposal. End each playback with "what's wrong or missing?"
- **Show, don't tell.** For anything they'll look at (a screen, page, layout, schedule, flow), include a small text sketch or ASCII mockup. If the look itself is their call and text isn't enough, offer a quick throwaway HTML mockup in its own message.
- **Spikes are allowed.** A quick throwaway build is often the cheapest way to learn. Offer one when useful; it gets no tests or plan, stays labeled throwaway, and you bring what it taught back into the conversation.

## 4. Lay out the approaches (its own message)

Once you understand what they want, brainstorm several real ways to build it, drop the weak ones (including any that fight the why or the existing work), and sketch the best two or three concretely with trade-offs. Recommend one and ask which they want. If they handed you the how, say you'll go with your pick. If there's truly one sensible way, say so and why the others don't fit.

## 5. Write the design, get approval

Say how big the work is; they can override.

| Size | Design doc |
|---|---|
| Small change | Short: each point below in a line or two |
| Project | Full: a talented builder could plan from it without asking them anything |

Cover: intent and why; goals, non-goals, anti-goals; constraints; **Approaches** (the options, trade-offs, which they picked and why); the parts of the how they decided; what's left to the builder (mark your own calls as yours).

Save it where it fits (in a repo: `docs/specs/YYYY-MM-DD-<topic>-design.md`, committed), unless they prefer elsewhere. If it's really several independent projects, agree an order and do them one at a time. If it grows mid-task, step up a size.

**Builder check (projects only).** Tell them a reviewer will read it first. Give a fresh subagent (or, without one, yourself in a cold read) this prompt:

```
You are a talented <domain expert>. You've been handed <doc path> and asked to plan the build. You cannot talk to its author. List only the questions you'd need answered before planning well: places where you'd have to guess and a wrong guess matters. For each, say why it changes the plan; rank by importance. Skip anything left to the builder, anything you could reasonably decide, and wording nitpicks. If nothing important is left, say "nothing important left".
```

Sort the answers: **already answered** (put it in the doc), **minor** (decide it, mark it as your call), **theirs** (bring these in one message, most important first). Update the doc, then hand it over with a short list of the calls you made. That is the only round of questions the check produces.

**Gate:** building (product code, scaffolding, installing dependencies, creating projects, starting an implementation skill) waits for their approval of the doc. Reading and exploring are fine. After approval, the next step is an implementation plan.

## Traps

- Offering a menu before they've described it. Options steer; ask first.
- Silent defaults. A default they never heard is one they couldn't reject.
- Writing the doc before laying out approaches.
- Explaining the process instead of asking the question.
- Treating "sounds good" to an idea as approval of a doc you haven't written.
- Building on from a spike. Keeping it is a new request that goes back through the gate.

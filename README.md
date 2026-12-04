# intent-first

An agent skill that makes your agent find out what you actually want, and why, before it builds anything: one sharp question at a time, a playback of what it heard, two or three concrete approaches with a pick, and a short design doc you approve before any code gets written.

Works with Claude Code and any agent harness that loads SKILL.md files or instruction rules.

## Why

Agents are very good at building, so they build fast on a guess. Common results:

- **The wrong thing, done well.** The agent filled the gaps with its own assumptions and never said them out loud.
- **Menus instead of understanding.** "Do you want A, B, or C?" before it knows why you want any of it.
- **Silent defaults.** Platform, language, and scope picked without a word, so you can't reject them.
- **Interrogation.** A wall of generic questions the repo already answers.

Knowing the *why* lets the agent make the hundred small decisions you never mention the way you would have. intent-first gets there in a few short messages, and skips itself entirely when the request is already clear.

## How it works

```
  request
     │
     ▼
  0. Triage ───── clear? just do it.  missing something? continue
     │
     ▼
  1. Look ─────── read the repo / spec / files first; never ask what they answer
     │
     ▼
  2. First msg ── echo it back + findings + ONE open question (or a short
     │            design to approve if there's one sensible way). Offer "just dive in".
     ▼
  3. Talk ─────── one specific question at a time, play back each part,
     │            text sketches for anything visual, spikes allowed
     ▼
  4. Approaches ─ 2-3 real options, trade-offs, a recommendation, you pick
     │
     ▼
  5. Design ───── short doc (small change) or full doc + builder check (project)
     │
     ▼
   approval ──▶ implementation plan ──▶ build
```

## Install

**Claude Code (personal, all projects):**

```bash
git clone https://github.com/RK905/intent-first /tmp/intent-first
cp -r /tmp/intent-first/skills/intent-first ~/.claude/skills/
```

**One project only:** copy `skills/intent-first` into `<project>/.claude/skills/`.

**Other harnesses:** point your agent at `skills/intent-first/SKILL.md`. Codex, Cursor, Gemini CLI, and others can load it as an instruction file or rule. The builder check uses a subagent if your harness has one; otherwise the agent does a cold read itself.

## Usage

The skill triggers on its own when a request to build or change something leaves important things unsaid. You can also call it directly:

```
/intent-first
```

| Input | What it is | Example |
|---|---|---|
| `request` | What you want built or changed, in your own words | `Add a way for members to vote on next month's book` |
| `context` (optional) | Spec, plan, files, or folders to read first | `docs/club-rules.md, src/members/` |
| `"just dive in"` (optional) | Opt out of the questions; the agent states its big calls and starts | `Just dive in, use whatever the app already uses` |

**Example session:**

```
You:   Add a way for members to vote on next month's book.

Agent: You want members to pick next month's book by vote, inside the
       existing club app. Today the organizer sets it by hand in
       admin/books.ts, and members are rows in members table with a
       joined_at date. Nothing does polls yet.
       What's prompting this: fairness, more engagement, or taking work
       off the organizer?
       Or if you'd rather I just dive in, say so.

You:   Organizer is burned out and people grumble the picks are random.

Agent: Then the vote should run itself. Voting closes before the meeting,
       and two members joined this month. Does someone who joins
       mid-round get a vote?

  ... playback, then:

Agent: Three ways: (A) one-member-one-vote poll, simplest; (B) ranked
       choice, fewer "nobody liked the winner" months; (C) nominations
       week then vote, more buy-in, more moving parts. I'd pick B with
       auto-close. Which way?

You:   B.

Agent: Small change. Short design saved to
       docs/specs/2026-12-04-book-vote-design.md: approaches, ranked
       choice with auto-close 48h before the meeting, mid-round joiners
       can vote (my call). Approve, and I'll write the plan.
```

## Tips

- Say *why* in your first message and you'll skip most of the questions.
- Point it at the spec or the folders that matter; it reads before it asks.
- "Just guess" works: it will propose something concrete and label it as its call.
- Use "just dive in" for quick tasks; the skill gets out of the way.
- It pairs well with [handoff-plan](https://github.com/RK905/handoff-plan) (turning the approved design into a plan), [fail-first](https://github.com/RK905/fail-first) (building it test-first), and [outside-review](https://github.com/RK905/outside-review) (reviewing the result).

## Credits

Based on the `brainstorming` skill from [obra/superpowers](https://github.com/obra/superpowers) by Jesse Vincent, licensed under MIT. See [NOTICE](NOTICE) for what changed.

## License

MIT. See [LICENSE](LICENSE).

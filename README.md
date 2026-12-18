# ⚓ Anchor

**A Claude skill that keeps planning conversations on their real goal.**

You start planning something with an AI. Twenty minutes later it is paraphrasing your own words back to you, polishing details that don't matter, or arguing about what you meant by "autonomous". Nobody is working on the original problem anymore.

Anchor gives Claude two habits:

1. **Drop the anchor.** Before planning, Claude pins the goal in one sentence, how you'll know it's done, and what doesn't matter right now.
2. **Check every step.** Before each reply, Claude checks whether it moves you toward the anchor. When the conversation drifts, it says so in one line and offers the way back.

Works in any language. Claude answers in yours.

## What it catches

| Drift | What it looks like | What Anchor does |
|---|---|---|
| Echo | Your words handed back as if they were progress | Adds a decision, risk or next step instead |
| Recency hijack | The last message becomes the whole goal | Reads it in light of the anchor |
| Semantic rabbit hole | A debate about what a word means | Picks the reading that serves the goal, says it in one clause, moves on |
| Detail fixation | Naming, wording, edge cases that change nothing | Parks them |
| Scope creep | "While we're at it…" | Parking lot |
| Premature solution | An answer locked in before the goal is clear | Asks the one question that matters |

## Example

```
You:    I want to plan how our app's agent can be autonomous for site managers.

Claude: ⚓ Anchor: a plan for an agent that saves site managers time on daily
        reports without someone checking each step.
        Done when: we know the first 2–3 tasks and how we'll test them in a pilot.
        Doesn't matter now: pricing, the agent's name.
        I'll read "autonomous" as "finishes the report alone, asks only when data
        is missing". Is this the anchor?
```

See [examples/](examples/) for full conversations.

## Commands

| Type | What happens |
|---|---|
| `anchor` | Shows the anchor, done-when, out-of-scope list and parking lot |
| `re-anchor` | Rewrites the anchor (you changed your mind, that's fine) |
| `drift check` | Grades the last few exchanges ✅ ⚠️ ❌ and gives the next step back |
| `anchor off` | Stops the checks for this conversation |

## Install

**Claude.ai and the desktop app**

1. Download `anchor.zip` from [Releases](../../releases), or zip the `anchor/` folder yourself (`zip -r anchor.zip anchor/`).
2. Go to **Customize > Skills**, upload the zip and turn it on.
3. Start a planning conversation, or just type "anchor".

**Claude Code**

```bash
git clone https://github.com/mmmrcbrv/anchor-skill.git
cp -r anchor-skill/anchor ~/.claude/skills/anchor
```

Then type `/anchor` or start planning. In Claude Code, Anchor can save the anchor to `ANCHOR.md` so it survives across sessions.

**Other agents** that support the open [Agent Skills](https://agentskills.io) format can load the `anchor/` folder as is.

## Repo layout

```
anchor/                    ← the skill (this folder is what you install)
├── SKILL.md
└── references/
    └── drift-patterns.md
examples/                  ← sample conversations, before and after
LICENSE
```

## Why

Research backs up the feeling: in [LLMs Get Lost In Multi-Turn Conversation](https://arxiv.org/abs/2505.06120) (Laban et al., 2025), top models performed 39% worse on average when a task was spread over several turns, mostly because they make early assumptions and then lean on their own earlier answers. Anchor is a lightweight, prompt-only way to push back on that in everyday planning chats. No code, no hooks, no setup.

## Related projects

Most anti-drift tools target coding agents: [north-star](https://github.com/dolevhayut/north-star), [stayontarget](https://github.com/bladehstream/stayontarget), [claude-focus](https://github.com/assafkip/claude-focus), [atlas](https://github.com/wede-wx/atlas), [intent-drift-skill](https://github.com/shauryagangrade/intent-drift-skill). Anchor is for the conversation itself: planning, strategy and decisions, in chat.

## Contributing

Issues and pull requests are welcome, especially new drift patterns with a before/after example and translations of the examples.

## License

MIT

---

**En español:** Anchor es una skill para Claude que mantiene el foco en conversaciones de planificación. Al inicio fija el objetivo en una frase (el ancla) y lo que no importa; en cada paso revisa si la respuesta ataca ese objetivo y avisa cuando la conversación se desvía. Funciona en cualquier idioma.

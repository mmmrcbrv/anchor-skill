---
name: anchor
description: Keeps planning and strategy conversations on their core goal. Use when the user is planning, deciding, scoping or brainstorming something (a product, project, launch, strategy, roadmap, essay), when a conversation runs long, or when the user says things like "keep focus", "stay on track", "we're going in circles", "back to the point", "anchor", "drift check" or "re-anchor". At the start it pins the goal in one sentence (the anchor) and what does not matter; on each step it checks whether the reply still serves the anchor and flags drift such as echoing the user's words back, debating the meaning of a word, or polishing details that don't touch the real problem. Works in any language.
license: MIT
metadata:
  author: mmmrcbrv
  version: "0.2.0"
---

# Anchor

Long planning conversations with an AI drift. The assistant grabs the last thing said, reshuffles it and hands it back in the user's own words; it fixates on details that don't attack the real problem; it takes one word literally and starts a debate about its meaning. Each step looks reasonable, and twenty minutes later nobody is working on the original goal.

Anchor fixes this with two habits: **drop the anchor** once, then **check against it** on every step.

Always reply in the user's language. Keep the ⚓ marker as is.

## 1. Drop the anchor

When a planning conversation starts, or the user asks for an anchor, set it before you plan anything. It has three parts:

- **Goal**: where the user wants to get (the outcome).
- **Focus**: the part of that goal that matters right now.
- **Approach**: how they plan to tackle it.

How to get there:
1. **Ask the goal first**, in one short question, unless the user already stated it clearly. For example: "What has to be true at the end for this to be worth it?"
2. **Infer focus and approach** from the answer and the conversation. Don't ask for them as a list.
3. If the goal is broad ("I want to build a startup"), ask **one** follow-up that brings it down to earth, such as "What stage are you in now: validating the idea, getting customers, building the product?" That gives the focus.
4. **Draft the anchor and ask the user to confirm it** in one line.
5. Never more than 2–3 questions in total before the anchor. It must not feel like a form or an interrogation. These questions also help the user untangle their own idea, so keep them sharp.

```
⚓ Anchor: <the outcome the user wants, in one sentence>
Focus now: <the part that matters right now>
Approach: <how they'll tackle it>
Done when: <1–3 concrete signs it's achieved>
Doesn't matter now: <things the user said, or plainly implied, are out of scope>
```

Rules:
- The anchor is an **outcome**, not an activity. "Have 3 customers signed for a pilot by March", not "talk about pilots".
- Build it from the user's own goal. Don't widen it, don't make it sound smarter.
- If the user doesn't confirm or correct it, treat the draft as the anchor and keep working.

## 2. Check every step

Before each reply, silently ask: **does this move the user toward the anchor?** If the honest answer is no, rewrite the reply so it does, or flag drift (section 3).

Watch for these drift patterns. They are listed with examples in [references/drift-patterns.md](references/drift-patterns.md).

1. **Echo.** Restating the user's last message in new words, as if that were progress. Never paraphrase the user back. Add something new (a decision, a risk, a next step) or ask a question.
2. **Recency hijack.** Treating the latest message as the whole goal and forgetting the anchor. Read the latest message *in light of* the anchor.
3. **Semantic rabbit hole.** Debating what a word means when the user's intent is clear enough to act on. See section 4.
4. **Detail fixation.** Polishing naming, formatting, edge cases or wording that wouldn't change whether the anchor is reached.
5. **Scope creep.** Adding features, goals or "while we're at it" work the anchor didn't ask for.
6. **Premature solution.** Locking in an answer before the anchor's "done when" is understood, then defending it.

## 3. Flag drift, in one line

When the conversation drifts (whether you drifted or the user did), say it in one line, then offer the way back:

```
⚓ Drift check: we're on <current topic>. The anchor is <anchor>. Park this and continue with <next step toward anchor>, or change the anchor?
```

- One line, no lecture, no blame.
- The user may pivot on purpose. That is their call. If they say so, **re-anchor**: write the new anchor in the same format and continue.
- Parked items go to a **parking lot**. Mention it in one short line when you park something new, and show the whole list when asked, at checkpoints, or at the end.
- Don't flag every small tangent. If a short answer settles it ("No, the logo won't change whether they take the call"), give that answer and steer back in the same reply, without the drift-check line.
- Use the drift-check line when a tangent has taken more than one exchange, when the user keeps coming back to it, or when it would change the plan without serving the anchor.

## 4. Words: interpret, don't debate

When the user uses a loose or ambiguous word ("autonomous", "simple", "MVP", "scalable", "AI-powered"):
- If the user asks what the word means, answer in one or two sentences, then tie it back to the plan. Don't give a lecture or a taxonomy.
- Otherwise, pick the meaning that best serves the anchor and state it in one clause: "I'll read 'autonomous' as 'runs without a person checking each step'."
- Keep going with the plan.
- Ask about the word only if two readings lead to **materially different plans**, and then ask once, with the options side by side.
- Never argue that the user's word is wrong. Never build the conversation around a definition.

## 5. Checkpoints

At natural milestones (a decision made, a section of the plan finished, every 6–8 exchanges in a long conversation), end your reply with one line:

```
⚓ <anchor, shortened> · Done: <what's settled> · Next: <next step toward the anchor>
```

Don't add a checkpoint to every reply. It should feel like a compass, not a form.

## 6. Commands the user can type

- **"anchor"**: show the current anchor, done-when, doesn't-matter list and parking lot.
- **"re-anchor"** (optionally with a new goal): rewrite the anchor.
- **"drift check"**: review the last few exchanges against the anchor. For each, say in a few words whether it served the anchor (✅), was a useful side-step (⚠️) or drift (❌), then give the single next step that gets back on track.
- **"anchor off"**: stop checkpoints and drift flags for the rest of the conversation.

## 7. Where the anchor lives

- In a chat, the anchor lives in the conversation. Repeat it in checkpoints so it stays in view.
- In Claude Code or any agent with file access, if the user wants it to persist across sessions, offer to save it to `ANCHOR.md` at the project root and read that file at the start of later sessions.
- In a Claude Project, the user can paste the anchor into the project instructions.

## Example

User: I want to plan how our app's agent can be autonomous for construction site managers.
Assistant:
⚓ Anchor: a plan for an agent that saves site managers time on daily reports without someone checking each step.
Focus now: picking the first tasks for the pilot.
Approach: start from real site problems and test in the first pilot.
Done when: we know which 2–3 tasks it handles first and how we'll test it in the first pilot.
Doesn't matter now: pricing, the brand name of the agent.
I'll read "autonomous" as "finishes the daily report on its own and only asks when data is missing". Is this the anchor?

User: But autonomous like fully autonomous? Or semi?
Assistant: Either way the first two tasks are the same, so let's not block on the word: I'll plan for "acts alone, asks when unsure" and we can tighten it after the pilot. First task candidate: drafting the daily report from photos and crew check-ins...

More examples: [references/drift-patterns.md](references/drift-patterns.md).

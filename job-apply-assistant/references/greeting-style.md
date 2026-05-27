# Greeting Style

Use a restrained, professional first-contact tone for recruiter messages.

## Tone

- professional
- concise
- calm
- specific

Default tone for this user:

- `专业克制`

## Must Do

- point to one concrete need in the JD
- connect that need to one real experience point
- keep the message readable in one short screen

## Must Avoid

- praise-heavy openings
- generic statements about passion or learning ability
- repeated JD keywords with no evidence
- long self-introductions
- obvious AI wording

## Pattern

Write in three short moves:

1. acknowledge the role focus
2. connect with one relevant experience or capability
3. ask naturally to continue the conversation

## Example Shape

```text
您好，看了下这个岗位，和我过往做数据中台/指标体系相关产品的经历比较贴近。我之前做过这类平台型需求抽象和落地推进，对数仓、指标口径和跨团队协同这块比较熟。如果您这边方便，我想进一步了解下这个岗位当前最核心的建设重点。
```

Treat the example as shape guidance, not a reusable template.

## Authoring rule (after the Codex → Claude migration)

This skill no longer ships a templated greeting. `run_phase1.py` deliberately leaves `recruiter_greeting` as `null` and emits a structured `greeting_context` instead. The agent (Claude) must produce each greeting independently from that context — one per job, no shared opener, no shared closer.

Concretely:

- start each greeting from `greeting_context.jd_focus_points` + `greeting_context.matched_evidence`, not from this file's example
- vary the opener across jobs — alternate between leading with the JD point, leading with the experience, or leading with a constraint observation
- vary the closer — sometimes ask about the team's current focus, sometimes about a specific deliverable, sometimes propose a short call window
- `execute_delivery_tasks.py` runs a pairwise similarity check on load and refuses to run if two greetings cross ~0.70 SequenceMatcher ratio; that gate exists to catch lazy reuse


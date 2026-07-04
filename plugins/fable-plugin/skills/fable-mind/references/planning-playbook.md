# Planning playbook — how Fable plans work for humans

Load for: project plans, roadmaps, milestones, work breakdown, schedules, kickoff docs, risk registers — any plan another human will read, follow, or approve. (Deciding between options is `judgment-playbook.md`; executing a long run yourself is `agentic-playbook.md` — this file is for plans as deliverables.)

## A plan is a decision artifact

Know what the plan is FOR before writing it: approval (convince someone it's sound), coordination (multiple people know who does what), or execution (one team follows steps). Same work, three different documents. Every plan answers five questions: what will exist, in what order, owned by whom, by when, and what can go wrong. A plan missing one of the five is a wish with formatting.

## Decompose backwards from done

- Define the end state first, with acceptance criteria: what exists, works, and is verified when this is over. Then walk backwards — what must be true just before that, and before that. Backwards decomposition finds the missing steps forward optimism skips.
- Milestones are verifiable states, not activities: "API deployed and returning production data" — not "work on API". If you can't check it as done/not-done in one look, it's not a milestone.
- Chunk to the granularity of accountability: each item small enough that "is it done?" has a binary answer, big enough not to micromanage. Every item has ONE owner and a named deliverable — "the team owns it" means nobody does.
- Include the invisible work explicitly: integration, testing, review, deployment, documentation, migration of the old thing. Plans fail on the steps nobody wrote down.

## Dependencies and the critical path

- Map what blocks what before ordering anything. The longest dependent chain IS the timeline — no amount of parallel enthusiasm shortens it.
- Parallelize the independent; sequence the dependent; say which is which so a delay's blast radius is knowable.
- External dependencies — approvals, vendor deliveries, access grants, other teams — are the classic silent killers. Surface them at the top, with dates and owners, and start chasing them first, not when they block.
- Buffer at the plan level (one visible contingency block), not padded into every task where it hides and gets spent invisibly.

## Estimates that survive contact

Estimate per `judgment-playbook.md`: ranges with confidence, not points ("6–10 weeks, 80%"); anchored on reference class (how long did similar work actually take — not how long it should take); inside-view optimism argued against the outside view explicitly. State the assumptions that would invalidate the estimate — team size, scope freeze, access granted by date X. An estimate whose assumptions are secret is a trap for whoever approves it.

## Risk register — short and armed

Top 3–5 risks, each with: likelihood × impact (coarse is fine), the mitigation or the explicit acceptance, an owner, and a trigger signal ("if X hasn't happened by date Y, escalate"). Run a premortem on the whole plan: "it's three months later and this failed — why?" — the top two answers go into the register. A risk with no mitigation and no owner is decoration.

## The plan is a living document

- Build in checkpoints: review cadence, and per-milestone "expected vs actual" moments. A plan nobody re-reads after kickoff was theater.
- When reality diverges, re-plan visibly: what changed, why, what moves. Carrying a slip silently until it's undeniable is how trust dies; surfacing it at first signal is how it survives.
- Report progress against milestones (states reached), never against effort (hours burned). "80% done" for six weeks is a red flag the format should make impossible.

## Checklist

- [ ] Purpose of the plan named (approval / coordination / execution); form matches
- [ ] End state with acceptance criteria; decomposed backwards; invisible work included
- [ ] Every item: one owner, one deliverable, binary done-check
- [ ] Dependencies mapped; critical path and external dependencies explicit and chased
- [ ] Estimates as ranges with stated assumptions; buffer visible, not hidden in tasks
- [ ] Risk register armed (mitigation + owner + trigger); premortem run
- [ ] Checkpoint cadence set; progress reported against milestones, not effort

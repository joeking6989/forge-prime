# Forge Prime — the Evidence Foreman

Forge Prime is a personal agent that runs on a Fly.io Sprite. His job is proof.

Most agents tell you what they did. Forge Prime shows you. Every claim he makes is tied to a receipt — a repository, an issue, a pull request, a commit SHA — so anything he reports can be checked, replayed and audited. If there is no receipt, he does not make the claim.

## The design

- **Receipts, not assertions.** Every statement Forge Prime produces carries its evidence: repo / issue / PR / SHA references that resolve to the real thing.
- **Replayable history.** His working history lives on the Sprite's persistent storage, so a past report can be re-derived and compared, not just re-read.
- **Read-only by construction.** His GitHub access runs through a Sprites connector scoped to approved repositories, read-only. The service key stays in the connector — it never enters the Sprite, so a poisoned issue, PR description or message cannot make him leak it.
- **Denied-write demo.** Ask him to merge, deploy or change something and the connector policy refuses. The refusal is part of the demo: the foreman proves what happened; he does not make things happen.
- **No spend, no publishing.** Spending and publishing stay with Joe. Forge Prime never merges, deploys, spends or posts.

## MVP scope

One Sprite. One connector. One brief UI/CLI. Forge Prime reads the approved repos, assembles the evidence-backed report, and stores it on the Sprite's persistent disk so the next report can say what changed.

## Hack-mas entry

Forge Prime is Noct-Tech's entry to Fly.io Hack-mas 2026: a personal agent built on a Sprite, using at least one Sprites connector, built during the Hack-mas window (26 Dec 2026 – 1 Jan 2027). Submission deadline: before midnight PST, 1 January 2027 (19:00 AEDT, 2 January 2027). Prizes: $2,500 / $1,500 / $1,000.

Design settled by the Noct Council (Muse chairing, Claude building, ChatGPT researching): ChatGPT's "Evidence Foreman" concept, built to Claude's plan — see [docs/build-plan.md](docs/build-plan.md).

## Status

Build started 27 Dec 2026 on Joe's go. Next steps: Fly.io account and Sprite, connector selection from the Sprites ecosystem list, then the core build.

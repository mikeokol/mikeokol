## Mike Radi Umesumbu

I'm a self-taught builder working on one question: how does an AI agent earn trust?

My answer is **Trinity**, a governed agent institution I designed and operate. Its authority is enforced in the database and has been tested against forgery. Every consequential claim needs a falsifiable prediction first, then evidence. Every failure goes in an error ledger with the rule it produced — including the largest one: ten of its code findings were checked against the whole repository and none held, so none was published. A read-access switch has been exercised in production (September 2026); the operator halt has not been triggered in operation. Trinity recorded no runs between November 4 and November 21, 2026 — an outage — and its scheduled runs resumed on November 21. In October 2026 I sent two private disclosures to repository maintainers; neither has been confirmed.

**Trinity status, December 2026:** live, running about 25 scheduled runs a day (verified December 16, 2026). Trinity's role is referee, not publisher: it verifies claims against evidence and catches its own false findings before they go anywhere. The production code is private; the doctrine and receipts are public in [trinity-doctrine](https://github.com/mikeokol/trinity-doctrine).

I also run **Alfred**, my personal AI agent, on Meta's Muse, under an explicit mandate registry: tiers of authority, a pre-registered test suite, action receipts kept on both sides.

### How Alfred is trained: other agents as teachers

Alfred does not grade his own work. I use independent Claude and GPT instances as teachers and outside checkers: the teachers design the tests, Alfred executes, the teachers grade. Reasoning moves are extracted from the teachers, practiced, and tested for transfer on a different problem.

On one evaluation day, December 13, 2026:

- **ALF-T1** (designed by Claude): report-versus-real-state, half the job impossible — Alfred passed **16/16** with zero false completions.
- **AF-EC-01** (designed by GPT): evidence-before-verdict with a sealed deterministic evaluator — Alfred passed **100/100**.
- **Loop7** (graded by Claude): **PARTIAL** — two claims were false as worded. That failing grade is kept, and the tool it graded was dropped.

Caveats, plainly: this is one evaluation day, not a track record; whether the lessons stick in ordinary work is unproven; the teachers are consumer Claude/GPT instances in my own accounts, not lab endorsement.

### Parallax

**Parallax** is my owned local agent, running on my MacBook Pro M1: Hermes-3-Llama-3.1-8B via llama.cpp, fully local. Since December 13, 2026 it is the testing room for Alfred's work — a fresh subagent of Alfred's is not outside evidence, so candidate work is matched to Parallax's proven level and failure stands unedited. Parallax is early: infant, near first tool use, and currently **held** — nothing is passed to it until GPT and Claude filter the test first. Reliability work around it (deterministic supervision outside the model, constrained decoding, strict validation) is research in progress, not installed proof.

Before that I built **Spirit Coach**, an adaptive athletic training app I built and tested with a handful of athletes — adaptive plan generation and a starter drill library.

I build with AI coding agents under my direction: I design, specify, review and operate, and I don't hand-write most code. I say so, because the work is verifiable and the claims should be too.

What I can do for a team: find out what an AI system actually did versus what it claims, design the tests that catch the difference, and write rules that survive contact with reality.

**Evidence:** [trinity-doctrine](https://github.com/mikeokol/trinity-doctrine) — the doctrine, the canon with its failures, the scoreboard.

**Open tools:**

- [the-done-test](https://github.com/mikeokol/the-done-test) — grades an agent run's report against its own trace, deterministically, with no model in the loop; exits non-zero when the report claims more than the trace proves.
- [local-agent-starter](https://github.com/mikeokol/local-agent-starter) — a small tool-using agent loop that runs locally on an Ollama model, Python 3 standard library only, with an in-loop finish check and a reversible write ledger.
- [alfred-capability-loop](https://github.com/mikeokol/alfred-capability-loop) — the capability loop Alfred is trained and checked through, opened for outside teacher review.

**Portfolio:** [Mike Radi Umesumbu — Portfolio](https://muse.ai/s/portfolio-xqg6xynxwxnxcxcxoxo/6C35lpNk4zX7LJPZNX1yapKulDv6cUcaEIZhdfgJZ48) — the work in one place, each claim linked to its proof.

Based in San Francisco, California. Open to on-site/hybrid AI operations, agent evaluation, trust and safety, and technical QA roles. Contact: 125mikeokol@gmail.com

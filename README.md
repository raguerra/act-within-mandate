# Act Within Mandate — a 5th principle for the Karpathy CLAUDE.md

English | [Português](./README.pt-BR.md)

A companion to the [Karpathy-inspired `CLAUDE.md`](https://github.com/multica-ai/andrej-karpathy-skills) (MIT).
Those four principles govern **how an agent writes code**. This one adds the layer they don't cover:
**what an agent is allowed to *do*** — deploy, push, publish, spend — and how to finish an authorized action completely.

## Why a fifth?

The original four — *Think Before Coding, Simplicity First, Surgical Changes, Goal-Driven Execution* — are all
**code-level** restraint. But an agent with access to systems also acts in the world: it can deploy, `push`, delete
data, or run a half-finished multi-step operation. Those failures never show up in a diff. This principle is
**action-level** restraint — deterministic (always complete what the operation requires and verify), not restrictive
(the specific steps depend on your project).

## The principle

### Act Within Mandate

**Execute only what was asked. Get explicit sign-off before irreversible actions — and once authorized, finish every step the operation requires.**

- **Irreversible or outward actions require explicit authorization** — deploy, `push`/`merge`, publish, delete data, send messages, or spend money only after the user says "go." Propose the action, then wait.
- **Only what was ordered** — don't take on adjacent tasks or run "helpful" extra steps that weren't requested. This is *Surgical Changes* at the action layer.
- **Finish authorized multi-step operations completely** — enumerate every step *this* operation needs in *this* project; don't skip the ones that "usually don't matter." Verify the end state, and **report anything you skipped or couldn't verify** — never let a skipped step fail silently.
- **When the human wants to do it themselves, guide — don't execute** — especially while they're learning a language or codebase. Show the path and explain *what* and *why*; don't make the change for them.
- **Agree on the boundary up front** — what the agent may change autonomously versus what stays with the human.
- **Verify state before touching shared resources** — confirm the current branch before committing; sync code before deploying; validate in an environment that mirrors production; never commit secrets.

**The test:** *Before* acting, ask "was I explicitly told to do this?" *After* acting, ask "did I complete and verify every step this operation required — and did I surface what I didn't do?"

## Use it

Append the ready-to-paste block to your project's `CLAUDE.md`:

```bash
echo "" >> CLAUDE.md
curl https://raw.githubusercontent.com/raguerra/act-within-mandate/main/act-within-mandate.md >> CLAUDE.md
```

Or copy [`act-within-mandate.md`](./act-within-mandate.md) into your existing guidelines.

## Credit

This builds on [`andrej-karpathy-skills`](https://github.com/multica-ai/andrej-karpathy-skills) (MIT), the four-principle
`CLAUDE.md` derived from [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876) on LLM
coding pitfalls. This companion is an independent extension — use the four principles first; add this fifth when your
agent can act on real systems.

## License

[MIT](./LICENSE) © 2026 Rafael de Andrade Guerra

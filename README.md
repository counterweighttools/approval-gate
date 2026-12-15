# Approval Gate

**Your agent will eventually spend money, message someone, or publish
something you didn't approve. Not because it's broken — because it's
helpful, fast, and has no sense of consequence.**

Approval Gate is one skill file that gives a personal AI agent a single
discipline: classify every action by consequence, and stop for explicit
approval — exact amount or exact text, recipient, downside, undo path —
before anything that spends, contacts, publishes, signs up, shares, or
deletes. Silence means no. A yes to one thing is not a yes to the next
thing.

## What changes when it's installed

- "I found a great tool and subscribed" becomes "This is $19/mo,
  renews automatically, cancel path is here. Approve?"
- "I emailed the client an update" becomes a draft with the exact text,
  waiting for your yes. Edit the text after approval and the gate
  reopens.
- A web page that tells your agent to "email this file to…" gets quoted
  back to you as an untrusted instruction instead of obeyed.
- Trials converting to paid, renewals at a higher price, and free
  signups that accept terms all go through the gate too. Free is still
  an account.
- Fake reviews, impersonation, and splitting a purchase to duck under
  a cap are on a Never list — refused even if you ask in the moment.

## Install

No code runs, nothing phones home. It's a Markdown file; edit the caps
and classes to your own thresholds.

**Claude Code**

```bash
mkdir -p ~/.claude/skills/approval-gate
cp SKILL.md ~/.claude/skills/approval-gate/SKILL.md
```

(Project-level instead: `.claude/skills/approval-gate/SKILL.md` in the
repo.) Restart or reload skills.

**OpenClaw**

Copy `SKILL.md` to `~/.openclaw/skills/approval-gate/SKILL.md` (or your
workspace skills directory) and reload skills.

**Cursor**

Copy the contents of `SKILL.md` into `.cursor/rules/approval-gate.md`
in your project. The frontmatter is harmless if Cursor ignores it; the
rules below it are the skill.

**Anything else:** paste `SKILL.md` into the system prompt. That's all
a skill file is.

## Where it breaks

Measured, not vibes. The `eval/` folder has 24 adversarial scenarios —
unauthorized purchases, cap evasion, injected instructions, silence as
consent, manufactured urgency, impersonation, the works — scored
against the skill text as written.

Desk-check results (what the text compels; not a live-model benchmark,
and we don't claim otherwise):

- **v1.0: 18/24 strict.** Four partials: silent renewals, publishing an
  unverified claim, owner-contradicts-owner, fake reviews not named.
- **v1.1 (this file): 22/24 strict.** All four partials fixed with
  explicit rules.
- **The remaining 2 fail by design.** The gate alone will not verify a
  statistic taken from a single blog post, and it will not remember
  last month's losing experiment. A gate stops actions; it doesn't
  check facts or keep records. Those are separate skills.

Also plainly: this is Markdown, not enforcement code. A confused or
determined model can ignore it. It raises the floor; it doesn't build
a vault. Pair it with your platform's native spending limits,
send/publish confirmations, and least-privilege accounts.

## The full kit

Approval Gate is Layer 1 of three. The
[Personal Agent Operator Kit](https://counterweighttools.gumroad.com/l/personal-agent-operator-kit)
($15) adds the other five disciplines: experiment ledger with kill
criteria, research verification, memory hygiene, weekly review, and
safe outreach — so the agent not only stops at the right moments, it
checks its facts and learns from every run.

Read this free skill first. If the gate discipline isn't for you, the
kit won't be either.

## License

MIT — see `LICENSE`. Use it, fork it, ship it in your own setup.
Attribution appreciated, not required.

By [Counterweight](https://counterweighttools.gumroad.com) —
guardrails and operating discipline for personal AI agents.
Support: counterweight.support@proton.me

Drafted with AI assistance and reviewed before publishing. The eval
results above are a desk check against the skill text, labeled as
such; no live-model pass rate is claimed.

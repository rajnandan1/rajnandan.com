+++
title = "Stop Re-explaining Your Codebase to Claude Code: Branch Memory That Survives the Session"
date = 2026-12-25
description = "Fresh Claude Code and Codex sessions forget your branch. A Capture-Carry-Check-Clean system for branch handoffs, repo rules, and auditable memory with Monot."

[taxonomies]
tags = ["ai", "agents", "llm", "engineering", "open-source"]

[extra]
toc = true
+++

For months, my mornings in Bengaluru started the same way.

Open Claude Code. Explain the branch. Explain what we tried yesterday. Explain why that obvious fix is wrong — usually because it breaks something we found out the hard way last week. Then finally start coding.

I'm a solo dev. Nobody else was going to write this context down for me.

This post is the system that stopped the daily re-briefing. It works with a plain Markdown file per branch, no tool required. At the end I show where [Monot](https://github.com/rajnandan1/monot), a plugin I built, automates parts of it.

## Context rot is the tax

A long session feels productive. It often isn't.

Old instructions compete with new ones. Dead ends stay in context. The model spends attention on history that no longer matters. Then you start a fresh session and lose the useful parts too.

That's the trap:

- Stay, and context rots.
- Restart, and memory resets.

Speed doesn't come from a bigger context window. It comes from deciding what deserves to survive the session. I wrote about the wider version of this in [Agent Harness Engineering vs Context Engineering vs Prompt Engineering](https://rajnandan.com/posts/agent-harness-context-prompt-engineering/): most "prompt problems" are context problems. This post is the narrow, daily case — one developer, one branch, one agent that keeps forgetting.

Anthropic's own guidance points the same way: [effective context engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) is about curating what the model sees, and Chroma's [context rot research](https://www.trychroma.com/research/context-rot) shows why stuffing more history in makes recall worse, not better.

## Write rules once, in the repo

Most re-explaining is not project history. It's rules.

"Don't edit generated files."
"Run this test, not that one."
"This service owns billing. That one only reads it."

If you have said it twice, write it down where the agent starts. A short `CLAUDE.md` or `AGENTS.md` beats a long prompt you paste from memory. Keep it boring. Keep it current. Delete rules that stopped being true. HumanLayer's guide to [writing a good CLAUDE.md](https://www.humanlayer.dev/blog/writing-a-good-claude-md) is the best short treatment I know.

Three tests for every line:

1. Would a new teammate need this on day one?
2. Is it still true this month?
3. Can the agent act on it without asking me?

If not, cut it. Rules files fail when they become documentation dumps. They work when they are short enough to trust.



## Capture, Carry, Check, Clean

Rules handle the stable parts. Branch state is the moving part. This is the framework I use for it.

### Capture

At the end of a session, capture only what changes the next decision:

- Goal of the branch
- Ticket or PR links
- Files that matter
- Commands that worked
- What we ruled out, and why
- The last open question

Not the whole transcript. The decisions. A useful handoff can be this small:

```markdown
Branch: fix/password-reset
Goal: reset links must go to the account's stored email
Ruled out: trusting the email in the request (account takeover)
Files: src/routes/forgot-password/, src/lib/mail.ts
Test: npm run test:auth
Open: does the same bug exist in the invite flow?
```

Six lines. That's enough for a fresh session to not repeat yesterday's mistake.

### Carry

Start the next session from that handoff, not from zero. One handoff per branch. `main` doesn't need one. A feature branch does, because that's where the unfinished reasoning lives.

Before asking for code, check the agent can answer: what are we doing, what did we already try, and what should it not touch? If it can't, fix the handoff first.

### Check

Don't trust memory you can't inspect. Whatever system you use — a Markdown file, notes app, or a tool — you should be able to open it, read it, and delete the wrong parts.

Black-box memory creates a new problem: debugging why the agent believes something false.

### Clean

Memory goes stale. Dates matter. Expiry matters. A decision from three months ago may be history, not instruction.

Review handoffs when a branch merges. Delete or archive them. Promote only the rules that proved durable into the repo.

Fast agents need less memory than you think. They need the right memory, still true.

You can do all of this manually with one Markdown file per branch. Honestly, start there. If the habit doesn't help, no tool will save it.

## Where Monot fits

Full disclosure: I built [Monot](https://github.com/rajnandan1/monot) to automate the Capture and Carry parts. It is branch-aware memory for Claude Code and Codex. Handoffs and facts live as plain Markdown under `~/.monot/`, so you can inspect, edit, or delete them. The name is from Assamese *mon* + *-ot*, "in mind".

Two pieces matter most to me.

First, repo rules. State a rule once, and later sessions get it at the start. Rules tied to particular files or commands surface when your work touches those files or commands, instead of taking space in every prompt. If a rule earns its place, `monot suggestions` can promote it into `CLAUDE.md` or `AGENTS.md`.

Second, `monot why`. Run it in a repo and it shows recent prompts, what memory was found, whether the agent received it, and if not, why — relevance score below the cutoff, already in context, expired, or the prompt was too short to search. It reads the local log only. No model call, and the log holds no prompt text.

That Check step is the point. Memory you can audit.



On a public synthetic test set — 18 made-up sessions, 59 prompts, 55 handwritten memories — 83% (35 of 42) of delivered memories were useful, and 86% (25 of 29) of ticket IDs, PR numbers, and paths carried over. Synthetic data, so treat it as a starting signal, not proof for your repo.

Honest limits: macOS on Apple silicon and Linux only. You install the binary first. Storage is local Markdown, but it's not fully offline by default — condensed session text is sent to Anthropic or OpenAI through your own Claude or Codex login for extraction and recall selection, unless you turn those off.

Free and MIT: https://github.com/rajnandan1/monot

If you read my [tagore post](https://rajnandan.com/posts/introducing-tagore/), the pattern will look familiar: small plugin, plain files, inspectable behaviour, no magic.

## Try it in 30 minutes

Don't rebuild your workflow today. Pick one active branch.

Write its handoff: goal, links, key files, commands, dead ends, open question. Start a fresh session from only that file. Ask the agent to summarise the branch before it writes code.

Notice what it gets wrong. Fix the handoff, not the prompt.

Do that for three days. You'll learn exactly what your agent needs to remember — and what was just noise.

That's the whole trick. Stop treating every session like day one.

Your agent should remember what it learnt yesterday.

---

### Further reading

- [Anthropic on context engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- [Chroma on context rot](https://www.trychroma.com/research/context-rot)
- [HumanLayer on writing a good CLAUDE.md](https://www.humanlayer.dev/blog/writing-a-good-claude-md)
- [Agent Harness Engineering vs Context Engineering vs Prompt Engineering](https://rajnandan.com/posts/agent-harness-context-prompt-engineering/) — my earlier post on the wider stack

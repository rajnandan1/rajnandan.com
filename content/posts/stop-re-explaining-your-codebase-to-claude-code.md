+++
title = "How to become ridiculously fast with Claude Code (never re-explain your codebase again)"
date = 2026-12-25
description = "Your agent should remember what it learnt yesterday. A plain-language system for branch handoffs, repo rules, and memory you can audit."

[taxonomies]
tags = ["ai", "agents", "llm", "engineering", "open-source"]

[extra]
toc = true
comment = false
social_image = "static/ogs/stop-re-explaining-your-codebase-to-claude-code/og-image.jpg"
social_image_alt = "Cover art with the text How to become ridiculously fast with Claude Code, never re-explain your codebase again, beside a terminal restoring memory from a previous session."
+++

**Your agent should remember what it learnt yesterday.**

For months, my mornings in Bengaluru started the same way.

Open Claude Code. Explain the branch. Explain what we tried yesterday. Explain why that obvious fix is wrong.

Then start coding.

I'm a solo dev. Nobody else was going to write this down for me.

So I built a system. It works with one Markdown file per branch — say `.agent/handoffs/fix-password-reset.md` in the repo, or `~/.agent-handoffs/<repo>/fix-password-reset.md` if you would rather not commit it. No tool required. At the end, I'll show where [Monot](https://github.com/rajnandan1/monot), a plugin I built, automates it.

## Stay and it rots. Restart and it forgets.

That is the whole problem in one line.

A long session fills up with dead ends. Old instructions fight new ones. A fresh session is clean — and clueless.

A bigger context window does not fix this. Choosing what survives does.

Anthropic calls this [context engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents): deciding what the model sees. Chroma's [context rot research](https://www.trychroma.com/research/context-rot) shows more history can mean worse recall. I wrote about the wider stack in [Agent Harness Engineering vs Context Engineering vs Prompt Engineering](https://rajnandan.com/posts/agent-harness-context-prompt-engineering/). This post is the daily case. One dev. One branch. One agent that keeps forgetting.

## Said it twice? Write it in the repo.

Most re-explaining is not history. It is rules.

- "Don't edit generated files."
- "Run this test, not that one."
- "This service owns billing. That one only reads it."

Put them where your agent actually reads them. For Claude Code that is `CLAUDE.md`. Codex reads `AGENTS.md`. They are not interchangeable — Claude Code can ignore rules that live only in `AGENTS.md` when a `CLAUDE.md` is present, so keep each file correct for its tool, or have one point at the other. HumanLayer's guide to [writing a good CLAUDE.md](https://www.humanlayer.dev/blog/writing-a-good-claude-md) is the best short version I know.

Every line must pass three tests:

1. Would a new teammate need this on day one?
2. Is it still true this month?
3. Can the agent act on it without asking me?

Fail one? Cut it.

A rules file is not documentation. It is a short list you trust.

## Capture. Carry. Check. Clean.

Rules are the stable part. The branch is the moving part. Four steps handle it.

### Capture: save decisions, not transcripts

At the end of a session, write only what changes the next decision, in that branch's handoff file: `.agent/handoffs/fix-password-reset.md`.

```markdown
Branch: fix/password-reset
Goal: reset links must go to the account's stored email
Ruled out: trusting the email in the request (account takeover)
Files: src/routes/forgot-password/, src/lib/mail.ts
Test: npm run test:auth
Open: does the same bug exist in the invite flow?
```

Six lines. A fresh session now knows the goal, the trap, and the test.

That is the picture to remember: **the password-reset branch**. Every step below uses it.

### Carry: start from the handoff, not from zero

One handoff per branch. `main` doesn't need one. `fix/password-reset` does, because that is where the unfinished thinking lives.

A fresh session does not find it by magic. Point it at the file in your first prompt:

```text
Read .agent/handoffs/fix-password-reset.md before doing anything.
Summarise the goal, what we ruled out, and the open question.
```

Or add one line to `CLAUDE.md` telling every session to read the handoff for its current branch first. Either way, name the path — an unnamed file is just a note to yourself.

Before asking for code, ask three questions. What are we doing? What did we rule out? What must we not touch?

If the agent can't answer, fix the handoff. Not the prompt.

### Check: never trust memory you can't read

Open it. Read it. Delete the wrong parts.

If you can't, you get a new bug: debugging why your agent believes something false. On the password-reset branch, that means it suggests trusting the request email again — politely, confidently, wrongly.

### Clean: old memory is history, not instruction

Dates matter. Expiry matters.

When the branch merges, delete or archive its handoff. Keep only rules that proved true, and move those into the repo.

Less memory. Still true. That is the goal.

Start manually. One Markdown file per branch, named in your first prompt. If the habit doesn't help, no tool will.

## I built Monot to do the carrying

Full disclosure: [Monot](https://github.com/rajnandan1/monot) is mine. It is branch-aware memory for Claude Code and Codex. Handoffs and facts are plain Markdown under `~/.monot/`. You can inspect, edit, or delete them. The name is from Assamese *mon* + *-ot*: "in mind".

Two parts matter most.

**Repo rules.** Say "run this test, not that one" once. Later sessions get it at the start. Rules tied to files or commands appear when your work touches them, not in every prompt. Good rules can be promoted into `CLAUDE.md` for Claude Code, or `AGENTS.md` for Codex, with `monot suggestions`.

**`monot why`.** Run it and see recent prompts, what memory was found, whether the agent got it, and if not, why. Too weak a match. Already in context. Expired. Prompt too short. It reads a local log only. No model call. No prompt text stored.

That is Check, made real. Memory you can audit.

On a public synthetic test — 18 made-up sessions, 59 prompts, 55 handwritten memories — 83% (35 of 42) of delivered memories were useful, and 86% (25 of 29) of ticket IDs, PR numbers, and paths carried over. Synthetic data. A starting signal, not proof for your repo.

Honest limits: macOS on Apple silicon and Linux only. Install the binary first. Storage is local Markdown, but not fully offline by default — condensed session text goes to Anthropic or OpenAI through your own Claude or Codex login, unless you turn extraction and recall-picking off separately (`extract = false` and `pick = false` — one does not disable the other). If a prompt names a document, condensed text from it can travel the same route.

Free and MIT: [github.com/rajnandan1/monot](https://github.com/rajnandan1/monot)

Same pattern as my [tagore post](https://rajnandan.com/posts/introducing-tagore/): small plugin, plain files, no magic.

## Try it in 30 minutes

Pick one active branch. Not your whole workflow. One branch.

Write six lines in `.agent/handoffs/<your-branch>.md`: goal, links, key files, test command, dead ends, open question.

Start a fresh session and name that path in the first prompt. Ask the agent to summarise the branch before it writes code.

Fix what it gets wrong in the handoff, not in the prompt. Repeat for three days.

You will learn what your agent must remember. And what was just noise.

Stop treating every session like day one.

**Your agent should remember what it learnt yesterday.**

---

### Further reading

- [Anthropic on context engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)
- [Chroma on context rot](https://www.trychroma.com/research/context-rot)
- [HumanLayer on writing a good CLAUDE.md](https://www.humanlayer.dev/blog/writing-a-good-claude-md)
- [Agent Harness Engineering vs Context Engineering vs Prompt Engineering](https://rajnandan.com/posts/agent-harness-context-prompt-engineering/)

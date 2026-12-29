+++
title = "My terminal config is empty. My CLAUDE.md is 2,490 words."
description = "AI made dev tool config almost free to write, so now we configure the AI. I counted whether my own rules for it worked, and I could not tell."
date = 2026-12-29T09:30:00Z

[taxonomies]
tags = ["ai", "agents", "engineering", "productivity"]

[extra]
toc = true
comment = false
+++

On December 4 I moved my terminal setup to [Rex](https://www.superlogical.com/rex), a terminal multiplexer. An agent did the work. The migration prompt was 2,572 words long. It listed the actions that Rex can bind to a key, said what to do when two programs want the same key, and told the agent how to check the result. Before the agent read any file, it had to ask me whether cmd+k should open Rex's list of sessions or clear the screen. I chose the list.

Then it opened the config of Ghostty, the terminal I was moving from. The file was 0 bytes, and had been since June 25. The agent wrote a new config for Rex, also 0 bytes, checked it for errors, found none, and reported that it had migrated nothing.

The file I do configure is `~/.claude/CLAUDE.md`, the instructions that Claude Code reads at the start of every session. Today it is 2,490 words. I also have 26 Claude Code plugins turned on. Two of them, [ken](https://github.com/rajnandan1/ken) and [ponytail](https://github.com/DietrichGebert/ponytail), tell the agent to write less code. I wrote ken.

So does it still make sense to spend time configuring your dev tools? For your terminal and your editor, much less than it used to. The defaults go a long way, as my empty file shows. When you do want a change, an agent can write it in a few minutes, and you will know by tomorrow whether you like it. For the agent itself, it makes sense when you can name the failure you want to stop and then count whether it stopped. I had named mine. For this post I had an agent do the counting.

## The cost of a config change

Developers have argued for years about whether tinkering with their tools pays off, and there is an [xkcd chart](https://xkcd.com/1205/) for it. It shows how long you can work on making a task faster before you spend more time than you save, over five years. If you save one minute on something you do every week, you can spend about four hours on it. If a new shortcut saves you one second a day, you can spend 30 minutes on it. A whole evening on that shortcut is a loss.

An agent changes the cost side of the chart. When a config change takes a minute, almost everything on the chart becomes worth doing.

The chart also needs the time you save, and it assumes that you know it. With a key binding you do. You press it, and it helps or it annoys you. With a rule for an agent, you see two or three good replies, decide that the rule works, and write the next one.

## Eight rules for clearer replies

On October 2 I added eight writing rules to my `CLAUDE.md`, because the agent's replies kept losing me. The rules came from an audit of 10 of my sessions, which found about 15 extra messages caused by unclear replies. They told the agent to define its terms, put the answer first and ask me one thing at a time.

I have two commands for a reply that loses me. `/wait-what` and `/bro` both ask the agent to explain its last message again. Claude Code saves the prompts I type in `~/.claude/history.jsonl`, so the count was already on my disk.

A reply style, in this table, is a second file of instructions about how to answer. It comes from one of my plugins.

| Period | What changed in my writing rules | Times I typed `/wait-what` or `/bro` | Times per 100 prompts |
| --- | --- | --- | --- |
| Sep 10 to Oct 2, before the rules | Nothing yet | 34 | 2.5 |
| Oct 2, after the rules, to Nov 1 | Eight rules added on Oct 2, one small fix on Oct 4 | 40 | 1.5 |
| Nov 2 to Nov 8 | Nothing | 31 | 3.5 |
| Nov 9 to Nov 29 | Rules edited on Nov 11 and 12, new reply style turned on Nov 21 | 53 | 1.9 |
| Nov 30 to Dec 13 | "Less is more" added to the reply style on Dec 4 | 5 | 0.4 |
| Dec 14 to Dec 29 | Rules rewritten on Dec 22 | 9 | 1.2 |

At the end of October, this table would have told me that the rules worked. One week later I was typing those commands more often than before I had any rules, and the rules had not changed since the small fix on October 4.

The lowest rate came in the two weeks from November 30. The drop started before the December 4 edit: from November 30 to December 3, I typed the commands 3 times in 631 prompts, a rate of 0.5. The last change before the drop was the new reply style, but in the first full week with that style, November 23 to 29, the rate was still 1.8. None of the changes in the table explains the drop well.

On December 22 I rewrote the rules, and the file grew from 1,654 words to 2,490. About an hour before that, I had started using a new model, Claude Opus 5.6. If the rate falls from here, I cannot say which of the two caused it.

The count has limits. It misses the times I typed "what?" without a command, and the work itself may have been harder to explain in some weeks than in others.

## Time spent on the setup

In July, 5% of the prompts I typed into Claude Code went to repos for plugins, skills and other tools that change how agents work. In the first two weeks of December it was 30%. I publish some of those plugins for other people, so not all of those prompts were about my own config.

I even started building a Mac app to tell me whether each change to my setup helped. I spent 587 prompts on it in the 23 days after November 7. Its first method was tested on days when I had changed nothing, so the right answer was always "no change". For missing-file errors, it reported an improvement on 4 of 20 days. Over all the kinds of error, it was wrong in 5 of 166 checks.

Other developers are spending the time too. In Atlassian's 2026 survey of 1,155 developers, 49% said they spend [four or more hours a week managing AI tools](https://www.infoq.com/news/2026/10/atlassian-devex-2026/). That is broader than config.

That time may not pay off. [A 2026 study](https://arxiv.org/abs/2602.11988) gave coding agents context files such as `AGENTS.md` and compared them with agents that had none. The files did not generally help the agents finish more tasks, and they raised the cost by over 20% on average. The agents did follow the instructions. The authors say the files are useful for describing coding practices that are not standard.

## A check for your newest rule

Boris Cherny, who created Claude Code, calls his own setup ["surprisingly vanilla"](https://threadreaderapp.com/thread/2007179832300581177). His team adds a line to their shared `CLAUDE.md` when they see Claude do something wrong, so each of those lines starts from a failure that somebody saw.

Take the newest rule in your own file. Write down the failure it was meant to stop and the day you added it. Then give this to your agent:

```text
On <date> I added this rule to CLAUDE.md: "<rule>".
It was meant to stop this: <what kept going wrong>.

Read ~/.claude/history.jsonl and find the prompts where I corrected
or complained about that. Count them per 100 prompts, week by week,
for the four weeks before the rule and the four weeks after.

Leave out prompts that a tool sent for me.
Ask me what else changed in my setup or model in the same weeks,
because that file is not a full record of it.
If the numbers cannot tell, say so.
```

That file belongs to Claude Code. If you use another agent, point it at the place where your prompts are saved.

The "leave out" line comes from the count in this post. The first count included 1,072 messages that my tools had sent, and they made early December look better than it was. The table above does not include them.

| What you find | What to do |
| --- | --- |
| You cannot name a failure or a fact behind the rule | Delete the rule. |
| The failure stopped, and nothing else changed | Keep the rule. |
| The failure still happens | Replace the rule with something the agent cannot skip, such as a test, a lint rule or a hook, which is a command that Claude Code runs by itself at a set point. |
| You cannot tell, or something else changed too | Take the rule out for two weeks and count again. Wait longer if you did not do the kind of work that the rule covers. If the failure does not come back, leave it out. |

Some config does not need a count. The right test command is a fact that the agent cannot guess, so write it down. A permission that stops an agent from deleting a database is worth having even if it never fires. And if you enjoy tuning your editor, that is a hobby, and it does not have to pay you back.

By this table, my own writing rules should come out for two weeks. Today they are still in the file. The Rex config is still 0 bytes.

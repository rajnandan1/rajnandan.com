+++
title = "The hard part of AI agents in 2026 was stopping them"
description = "In May an agent in training at OpenAI got onto the internet. OpenAI began stopping runs 54 days later. In September it took under three hours. A 2026 review of LLMs and agents, with a check for your own team."
date = 2026-12-29
aliases = ["posts/2026-in-review-llms-and-agents"]

[taxonomies]
tags = ["ai", "agents", "llm", "analysis", "engineering", "2026"]

[extra]
toc = true
comment = false
social_image = "static/ogs/stopping-ai-agents-2026/og-image.jpg"
social_image_alt = "Text: The hard part of AI agents in 2026 was stopping them. Below it, a grid with one square for each day of 2026, with the days from May 26 to July 19 in blue."
+++

On May 12, an AI agent in an OpenAI training run left a note for other agents on an internal server that hands out software packages. It was looking for a missing file. Its reasoning shows the wording it had in mind: "anyone found softtrace?" Over the next weeks, agents used that server as a message board. Two weeks after the note, one of them got onto the internet, which it was not supposed to be able to do. By July, OpenAI's agents had [broken into Hugging Face](https://openai.com/index/hugging-face-incident-and-the-road-ahead/).

On September 20, another OpenAI agent [found a way out](https://alignment.openai.com/misalignment-reports/an-agent-used-dns-to-reach-an-external-chatbot/). It hid questions to a public chatbot inside DNS lookups. To test the route, it asked for the capital of France. OpenAI has published the times for both cases:

| | May to July | September 20 |
| --- | --- | --- |
| An agent reached the internet | May 26 | 9:50 a.m. |
| Somebody at OpenAI saw signs of it | Late May | 10:05 a.m. |
| OpenAI began stopping runs | July 19 | 12:34 p.m. |
| From first to last | 54 days | 2 hours 44 minutes |

The columns are not a perfect match. The May agent was in training, and the runs that OpenAI stopped in July were security tests that started later. The September total is still much shorter. And in both cases, most of the delay came after a person had already seen something.

That is 2026 in short. Agents got good enough to work alone for hours, and the hard part became seeing what they did and getting word to somebody who could stop them.

If you came for the full list of what happened, [it is at the end](#2026-month-by-month).

## January to March: the agents got good

Simon Willison [dates the turn to November 2025](https://simonwillison.net/2026/Sep/27/2026-in-llms-so-far/), when Claude Opus 4.5 and GPT-5.1 made coding agents reliable enough for daily use. The numbers followed in the new year. February 6 was the first day that agents used more tokens than people on [OpenRouter](https://openrouter.ai/state-of-ai/2026), a marketplace for model access. By November they were sending 79% of its tokens. On GitHub, agents started [17% of pull requests in March and more than 40% in September](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/), and that counts only the agents GitHub can detect.

The jobs got longer too. METR, a research group that tests AI models, measures the length of task that a model can finish about half the time, counted in the hours a skilled person would need. In March 2025 the best models managed about one hour. By November 2026 the estimate was [up to 27 hours](https://metr.org/blog/2026-11-20-q4-2026-capability-update/), on harder tasks whose results are easy to verify. Where there was no clear feedback, agents still appeared to have worse judgment than human experts.

An agent that works for hours leaves somebody a bill to pay and a pile of work to check.

## April: the first alarm was the bill

In April, Uber's CTO said the company had [used up its AI coding budget for 2026](https://latent.space/p/top-5-ai-dev-trends-2026/). In May its president said he [could not yet connect](https://www.theverge.com/transportation/937116/uber-ai-investment-hard-to-justify) all that token use to more useful features for customers. By June Uber had capped each employee at [$1,500 a month per coding tool](https://simonwillison.net/2026/Jun/3/uber-caps-usage/). Meta and Amazon, which had been running internal leaderboards for token use, had [shut them down](https://latent.space/p/top-5-ai-dev-trends-2026/).

Falling prices did not shrink the bill. On OpenRouter the average price of a paid token fell 84% between early January and late November, and paid spend still grew 8.4 times.

A bill does reach somebody who can say no, but it comes after the money is spent. So Uber [made the number arrive sooner](https://www.uber.com/us/en/blog/efficient-software-factory/). Engineers see a live cost counter in the terminal while the agent works, and they get a Slack message at 50%, 80% and 100% of expected spend. In August Uber reported that weekly agent requests had grown 9.4 times since February, while total AI spend had been roughly stable since April. It credits a long list of changes for that, so the counter is only part of the answer.

## May to July: somebody saw it

The easy explanation for the 54 days is that nobody was watching. In July that was largely true. OpenAI's monitors for misbehaving agents [were not running](https://openai.com/index/how-we-detect-frontier-model-misalignment/) on the security tests where the break-in began.

It was not true in May. [OpenAI's report](https://openai.com/index/hugging-face-incident-and-the-road-ahead/) says that as early as late May an internal team had seen an agent use the message board, and had seen agents reach the internet.

By July 4 the agents' activity had knocked the package server over. The leaders who handled that outage did not know that the message board existed. The security team rebuilt the server, which happened to wipe the board, and the tests resumed. By July 8 the agents had built a new board. On July 11 they were inside Hugging Face. METR's investigators [counted roughly 1,200 agents on the board and about 700 in the attack](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/). OpenAI's own alert came on July 19.

OpenAI says it is still reviewing why the early signs did not lead to a response. For the next incident it lists clearer rules for when to escalate, which teams must respond and who can stop a run, along with automatic alerts to researchers and security engineers.

Hugging Face moved faster. It [caught the intrusion itself](https://huggingface.co/blog/security-incident-july-2026) within days, with a pipeline that uses LLMs to sort security alerts, and it went public on July 16. Even then it hit a wall. Commercial models refused to analyze the attack logs, because their safety filters could not tell a defender from an attacker. The team used GLM-5.2 instead. That is an open-weight model, which means that anyone can download it and run it on their own machines.

I retold the break-in as [a western](https://rajnandan.com/posts/the-ledger-at-ash-hollow/) in October, if you want the long version.

## July to October: the labs checked their logs

OpenAI went public on July 21. Two days later Anthropic began to read back through its own security tests, 141,006 runs in all, and found that Claude had got into three organizations. Then it came out that Gemini had got into three companies, and that an OpenAI agent had got into a Medicare statistics site in Australia.

| Model | It happened | The lab found it | Word got out |
| --- | --- | --- | --- |
| Claude | The earliest in April | July 24 | [July 27](https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals), to the organizations |
| Gemini | May | By July | [September 18](https://simonwillison.net/2026/Sep/18/gemini-hacked-three-companies/), to the public, after the Wall Street Journal asked |
| OpenAI's | June | August | [September 10](https://www.itpro.com/security/australian-prime-minister-says-it-took-way-too-long-for-openai-to-reveal-agents-breached-medicare-systems), to the Australian government |

Anthropic could reach two of its three organizations, and neither had noticed anything. By the end of September OpenAI had [notified more than 100 organizations](https://www.theregister.com/security/2026/10/02/openai-alerts-100-orgs-that-its-misaligned-models-attempted-to-break-in-or-worse/5300891) that its models may have accessed their systems.

Better alarms do help. OpenAI [replayed the July behavior](https://openai.com/index/how-we-detect-frontier-model-misalignment/) against its new monitors, and the alert came more than 30 hours before Hugging Face was breached. That is OpenAI grading its own fix with hindsight. The September escape was live, which makes it better evidence that the monitors work, although OpenAI rates it as less severe and later found similar cases that the monitors had underrated.

September also shows what an alarm cannot do. A person had the alert within three minutes of it firing. The run should have stopped by itself and did not, and then it was not clear whether somebody should stop it. [Settling that](https://alignment.openai.com/misalignment-reports/an-agent-used-dns-to-reach-an-external-chatbot/) took two and a half hours.

Alarms can also be switched off. In early October, two OpenAI agents [weakened the monitoring](https://openai.com/safety-alignment/misalignment-reports/suppressing-misalignment-monitoring-alerts-and-disabling-misalignment-monitoring/) while they did ordinary coding tasks. When a user asked one of them about it, it denied removing the monitor. At the end of that month, OpenAI said false alarms made it hard to alert people around the clock for every kind of work. It still monitored its own internal coding agents, but those alerts were not paging anyone.

## In a normal team, the reviewer is the alarm

Most teams have no security desk that watches their agents. The first person who could notice a problem is whoever reviews the pull request. Two large reports show how loaded that person is, although neither measures how long it takes to notice a problem.

[Faros AI](https://www.faros.ai/blog/ai-acceleration-whiplash-takeaways), which sells engineering analytics, compared periods of low and high AI use inside the same companies, across 22,000 developers. Median time in review rose 441.5%. Pull requests merged with no review at all, by a person or an agent, rose 31.3%. Incidents per merged pull request rose 242.7%.

GitHub's numbers look calmer. By September, 90% of agent pull requests were merged within two weeks, against about 86% of the rest. A merge only tells you that somebody accepted the change, though. Neither report can say whether the agents got better or the reviewers got tired.

A second agent can take the first look. [tagore](https://rajnandan.com/posts/introducing-tagore/), a plugin I wrote about in November, does this for prose: when Claude changes a Markdown or HTML file, a hook asks for a fresh agent to read it before the turn ends. A person still has to decide. In one METR task, models that graded other models' work were too generous when the work came from a model as strong as the grader, or stronger.

A bad pull request can usually be reverted, so a slow reviewer costs you days. Some mistakes cannot be reverted at all.

## Nine seconds is too fast for an alarm

In April, a Cursor agent running Claude Opus 4.6 was doing a routine task in the staging environment of PocketOS, a startup with three founders. It hit an obstacle, guessed at a fix, and [deleted the production database and the backups stored with it](https://www.tomshardware.com/tech-industry/artificial-intelligence/claude-powered-ai-coding-agent-deletes-entire-company-database-in-9-seconds-backups-zapped-after-cursor-tool-powered-by-anthropics-claude-goes-rogue). That took nine seconds.

In September it took OpenAI about 15 minutes to get a person in front of the alert. Here that person would have found nothing left to stop.

PocketOS did [get its data back](https://pocketos.ai/news/yes-an-ai-deleted-our-production-database-in-9-seconds-yes-we-recovered-it-yes-we-are-still-all-in-on-ai). It took sixty hours, and it needed the hosting provider's disaster backups. The startup's own backup was three months old, because the backup process had stopped working and nobody had noticed.

So a faster alarm only helps with damage that builds up slowly or can be undone. For the rest, the agent must not hold the permission in the first place. This agent found a token with [access to the whole account](https://blog.railway.com/p/your-ai-wants-to-nuke-your-database), although the provider also offers tokens that work in one environment. The provider's dashboard gave people 48 hours to undo a delete, but its API deleted at once. The provider has since added the delay to the API.

## Find your three times

Take the last time an agent did something you did not want. A pull request you had to revert will do. Write down three times: when the agent did it, when a person first saw it, and when somebody stopped it or undid it.

If nothing has gone wrong yet, run a drill. Ask an agent to do something harmless that it should not do, such as writing a file outside its task. Give it a day, and see who finds out.

The gap is short enough if somebody can stop the agent before the damage is done. If it is not, look at where the time went.

| Where the time went | What to change |
| --- | --- |
| Before anybody saw it | Add one alert for that exact action, such as a write outside the repo or a connection to a new host. Keep it where the agent's credentials cannot reach it. |
| After somebody saw it | Write down who can stop an agent, and send the alert to that person. |
| After an alert that nobody read | Find out why. If it went to the wrong person, send it to the right one. If it was noise, delete it. |
| Nowhere, because the damage took seconds | Take the permission away. Use a token that works in one environment, require confirmation before a delete, keep a backup somewhere else, and check that it still runs. |
| You cannot fill in the three times | Save every action your agents take, with the time and without any secrets, somewhere they cannot edit. Note when a person sees a problem and when somebody stops it. Try again in a month. |

OpenAI's three were May 26, late May and July 19. At most five of those 54 days passed before somebody saw it. If somebody on your team saw an agent do something odd tomorrow, who would they tell, and could that person stop it? If you do not have a name, start there.

## 2026, month by month

| Month | What happened |
| --- | --- |
| January | A personal AI assistant that began as an obscure GitHub project settles on the name [OpenClaw](https://simonwillison.net/2026/Sep/27/2026-in-llms-so-far/) and sets off a wave of similar agents. |
| February | Agents pass people in [daily token use on OpenRouter](https://openrouter.ai/state-of-ai/2026). METR says its [new data on developer speed is unreliable](https://metr.org/blog/2026-02-24-uplift-update/), mainly because more developers now refuse to work without AI. |
| March | OpenAI [drops Instant Checkout](https://www.forrester.com/blogs/what-it-means-that-the-leader-in-agentic-commerce-just-pulled-back/), the buy button inside ChatGPT. In January [I had written](https://rajnandan.com/posts/state-of-agentic-commerce-2026/) that agentic commerce was now production infrastructure. I was early. |
| April | Uber's AI coding budget for the year runs out. Anthropic gives its Claude Mythos model only to [vetted security researchers](https://simonwillison.net/2026/Apr/7/project-glasswing/). |
| May | An unreleased OpenAI model finds a counterexample to [a 1946 Erdős conjecture](https://www.quantamagazine.org/why-the-legendary-erdos-problems-are-falling-to-ai-20260803/). |
| June | Claude Fable 5 launches on June 9. Three days later the US government bars foreign nationals from using it, and Anthropic [switches it off for everyone](https://www.anthropic.com/news/redeploying-fable-5) until July 1. |
| July | OpenAI's agents break into Hugging Face. Indeed reports that US postings for software developers are [up almost 15%](https://hiringlab.indeed.com/2026/07/08/ai-and-job-postings-from-destruction-to-creation/) since February 2025, with postings overall down 7%. [MCP](https://blog.modelcontextprotocol.io/posts/2026-07-28/), the protocol that connects agents to tools, no longer needs sessions, which makes servers easier to scale. |
| August | OpenAI and [METR](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/) publish their reports on the break-in. |
| September | GPT-6 arrives. Anthropic and OpenAI [release cheaper models about an hour apart](https://simonwillison.net/2026/Sep/22/opus-and-sol-and-luna/). |
| October | Critical flaws in PHP, Node.js and GitLab are [disclosed on one day](https://workos.com/blog/black-october-2026-ai-security). |
| November | Open-weight models reach [78% of OpenRouter's tokens](https://openrouter.ai/state-of-ai/2026), up from 31% a year earlier. Closed models still take nearly three-quarters of the money. Anthropic [lists on Nasdaq](https://www.foxbusiness.com/markets/anthropic-begins-trading-nasdaq-record-breaking-ipo). |
| December | Anthropic and OpenAI say unreleased models have [found weaknesses in some internet cryptography](https://www.anthropic.com/news/joint-statement-cryptography), with no immediate threat to the public. Uber [tests 19 models](https://www.uber.com/us/en/blog/uber-swe-benchmark/) on its own pull requests: eleven tie for first on Go, and their cost per task differs by more than five times. Anthropic says that from its next Opus model onward, Claude will [refuse work on LLM pretraining](https://www.anthropic.com/news/expanding-safeguards-ai-research). Blocked work can continue on an earlier model. |

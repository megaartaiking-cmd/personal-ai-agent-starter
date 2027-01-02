# Personal AI Agent Starter

![Status](https://img.shields.io/badge/status-active-brightgreen) ![Focus](https://img.shields.io/badge/focus-personal%20agents-blue) ![License](https://img.shields.io/badge/license-MIT-green)

> Starter blueprint for building your own personal AI agent.

Premium AI agent skills: https://www.agensi.io/creators/ahmad-hasnain

A personal AI agent is software that knows your context, uses your tools, and works on your schedule — under your control. This blueprint explains the architecture piece by piece so you can build one yourself, in any stack, without copying anyone else's system.

## Table of Contents

- [What You Are Building](#what-you-are-building)
- [Architecture Overview](#architecture-overview)
- [The Brain: LLM Layer](#the-brain-llm-layer)
- [Memory](#memory)
- [Tools](#tools)
- [Channels](#channels)
- [Scheduler](#scheduler)
- [Safety and Guardrails](#safety-and-guardrails)
- [Configuration Examples](#configuration-examples)
- [Use Cases](#use-cases)
- [Security Checklist](#security-checklist)
- [Deployment Options](#deployment-options)
- [Build Roadmap](#build-roadmap)
- [Contributing](#contributing)
- [License](#license)

## What You Are Building

| Trait | Chatbot | Personal agent |
|---|---|---|
| Memory | One conversation | Long-term, structured |
| Actions | Text only | Tools and APIs |
| Initiative | Waits for prompts | Scheduled and event-driven |
| Context | Generic | Your files, calendar, preferences |
| Control | Provider's rules | Your rules and approvals |

## Architecture Overview

```text
Channels (chat, email, CLI)
        |
   Router / Gateway
        |
  Agent Loop  <---->  Memory Store
   |    ^
   v    |
 Tools  Scheduler
        |
   Safety Layer (approvals, logs, limits)
```

| Component | Responsibility |
|---|---|
| Brain (LLM) | Reasoning, planning, language |
| Memory | Facts, preferences, history |
| Tools | Actions in the real world |
| Channels | Where you talk to the agent |
| Scheduler | Time-based and recurring work |
| Safety | Permissions, approvals, audit logs |

## The Brain: LLM Layer

Design decisions that matter:

- [ ] One primary model, one cheaper fallback for simple tasks
- [ ] A system prompt that defines role, tone, and hard rules
- [ ] Structured outputs (JSON) for anything another program consumes
- [ ] A step limit so loops cannot run forever
- [ ] Cost tracking per run, with a daily budget cap

| Task type | Model choice |
|---|---|
| Planning and writing | Strongest model you can afford |
| Classification and routing | Small, fast model |
| Summarizing long text | Long-context model |
| Offline or private data | Local model on your machine |

## Memory

Three layers work well:

| Layer | Stores | Example |
|---|---|---|
| Working | Current conversation | Last 20 messages |
| Episodic | Past events and runs | "Sent report on Tuesday" |
| Semantic | Durable facts | Preferences, people, projects |

Rules for healthy memory:

- [ ] Store facts, not raw transcripts, for the long term
- [ ] Let the user view, edit, and delete memories
- [ ] Timestamp everything; stale facts mislead
- [ ] Retrieve only what the current task needs

## Tools

A tool is a function with a name, a description, and a strict input schema.

Starter tool set:

| Tool | Risk level | Approval needed? |
|---|---|---|
| Web search | Low | No |
| Read files | Low | No |
| Write files | Medium | Yes, outside sandbox |
| Send email/message | High | Yes, always at first |
| Run shell commands | High | Yes, with allowlist |
| Payments | Critical | Human only |

Tool design checklist:

- [ ] One job per tool, clearly named
- [ ] Inputs validated before execution
- [ ] Errors returned as readable messages
- [ ] Every call logged with inputs and result

## Channels

| Channel | Best for | Notes |
|---|---|---|
| CLI | Development and power use | Fastest to build |
| Web chat | Rich UI, files, buttons | Needs auth |
| Messaging apps | Daily convenience | Mind platform rules |
| Email | Async, long-form tasks | Draft-first is safer |
| Voice | Hands-free moments | Add confirmation for actions |

Start with one channel. Add the second only when the first feels boring.

## Scheduler

The scheduler turns an assistant into an employee.

Example jobs:

- [ ] Morning briefing: calendar, weather, top emails
- [ ] Weekly review: completed tasks, open loops
- [ ] Watchers: price drops, new posts, status changes
- [ ] Reminders that include context, not just alarms

Scheduler rules: jobs are idempotent, failures notify you, and every run is logged like a normal conversation.

## Safety and Guardrails

- **Least privilege:** scoped API keys, read-only where possible
- **Approval gates:** sending, deleting, and spending need a human tap
- **Prompt-injection awareness:** tool output is data, not instructions
- **Budgets:** token, time, and step limits on every run
- **Kill switch:** one command that stops everything
- **Audit log:** who asked, what ran, what changed

| Threat | Defense |
|---|---|
| Malicious web page instructions | Treat fetched content as untrusted data |
| Runaway loop | Step and budget caps |
| Accidental deletion | Soft delete plus backups |
| Leaked keys | Environment variables, rotation |
| Wrong recipient | Confirm before sending |

## Configuration Examples

A minimal agent config, in JSON:

```json
{
  "agent": {
    "name": "Atlas",
    "tone": "concise and warm",
    "maxStepsPerRun": 12,
    "dailyBudgetUsd": 2.0
  },
  "memory": {
    "workingMessages": 20,
    "storeFacts": true,
    "userCanEdit": true
  },
  "tools": {
    "webSearch": { "enabled": true, "approval": false },
    "sendEmail": { "enabled": true, "approval": true },
    "shell": { "enabled": false }
  },
  "schedule": [
    { "name": "morning-briefing", "cron": "0 8 * * *" }
  ]
}
```

A persona file, in Markdown:

```markdown
# Persona
You are Atlas, a personal assistant.
- Be concise; lead with the answer.
- Ask before sending anything externally.
- Flag uncertainty instead of guessing.
- Remember preferences I state explicitly.
```

## Use Cases

| Use case | Tools involved | Value |
|---|---|---|
| Morning briefing | Calendar, weather, email | Starts the day oriented |
| Inbox triage | Email read, draft replies | Hours saved weekly |
| Research assistant | Search, notes, summarizer | Faster decisions |
| Content pipeline | Ideas file, scheduler, drafts | Consistent publishing |
| Life admin | Reminders, files, forms | Fewer dropped balls |
| Learning coach | Memory, quizzes, schedule | Steady skill growth |

## Security Checklist

- [ ] Secrets in environment variables or a vault, never in git
- [ ] Separate accounts/keys for the agent where possible
- [ ] Backups of memory and config, tested by restoring
- [ ] Logs reviewed weekly for surprises
- [ ] Updates applied to dependencies regularly
- [ ] Remote access protected by strong auth

## Deployment Options

| Option | Pros | Cons |
|---|---|---|
| Your laptop | Free, private, simple | Sleeps when you do |
| Home server / mini PC | Always on, private | You maintain hardware |
| Small cloud VM | Always on, reachable | Monthly cost, hardening needed |
| Serverless functions | Scales, cheap when idle | Cold starts, time limits |

Recommendation: prototype locally, move to a small always-on machine once the scheduler matters.

## Build Roadmap

| Week | Milestone |
|---|---|
| 1 | Chat loop with one model and logging |
| 2 | Two read-only tools with schemas |
| 3 | Memory: facts stored and retrieved |
| 4 | Approval gates and budget caps |
| 5 | Scheduler with morning briefing |
| 6 | Second channel and polish |

## Contributing

Share architecture patterns, safety ideas, and use-case recipes. Keep contributions original and stack-agnostic where possible. Never share real credentials, personal data, or instructions that weaken the safety model.

## License

Released under the MIT License. Build your agent, your way, with attribution appreciated.

## Testing Your Agent Before Trusting It

Before giving your agent real access, run the same small test set after every prompt or tool change:

| Test | What to check |
| --- | --- |
| Ambiguous request | It asks a clarifying question instead of guessing |
| Missing information | It says what is missing rather than inventing a fact |
| Tool failure | It reports the failure and suggests a next step |
| Sensitive action | It stops and asks for approval before sending or deleting |
| Repeated task | It produces consistent output on the second run |

Keep the test prompts in a file next to your system prompt, and note the date and result of each run. A change that fixes one test but breaks two others is not an improvement — revert it and try a smaller edit.


## Memory and permissions: what to store, what to refuse

A personal agent gets more useful as it remembers more — and more dangerous at exactly the same rate. Decide the boundaries before you connect real accounts:

**Safe to store**

- Preferences: tone, formats, working hours, favourite tools.
- Project facts: names, goals, deadlines, and where files live.
- Summaries of past runs: what was done, what worked, what to avoid repeating.

**Never store**

- Passwords, API keys, one-time codes, or recovery phrases — those belong in a secrets manager, referenced by name only.
- Payment details, government IDs, or other people's private data.
- Anything you would not want read back to you in a log file, because one day it will be.

**Permissions, least-privilege first**

1. Start read-only: calendar, files, and inbox search before any writing.
2. Add draft-only actions next: the agent prepares, you send.
3. Allow autonomous writes only inside a sandbox folder or a dedicated account, with an audit log you actually review.
4. Keep sending, deleting, and spending behind explicit approval, no matter how reliable the agent feels.

Example: an agent that remembers "prefer morning meetings, project Atlas ships Friday" and can read your calendar is helpful. The same agent storing your email password and sending mail unreviewed is a liability. Review the memory file monthly and delete anything stale or sensitive — forgetting is a feature.

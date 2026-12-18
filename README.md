# 2027 Content Engine

**An AI team that runs a solo creator's content business in the background.** It finds events and brand deals, drafts posts, newsletters and pitches, tracks payments, and learns from every edit. The creator only decides and hits send.

Built with [Claude Code](https://claude.com/claude-code) as the main brain, plus Muse (Instagram), Grok (X) and Claude Duet (daily inbox helpers). Everything is stored in Notion.

**[See the one-page visual explainer →](docs/index.html)**

Built by **Harneet Dhillon**, SF creator and growth marketer.

> This is a public, one-time snapshot of a private system (Dec 2026). Real names, money, emails, voice samples and workspace IDs are removed. The `template/` folder is a starting point you can adapt.

---

## At a glance

| | |
|---|---|
| **17** skills | one per job (events, pitches, payments, planning, briefs...) |
| **9** scheduled cloud tasks | run on their own, Tue to Sun |
| **4** AI helpers | share one rulebook in Notion |
| **1** weekly session | 90 minutes on Sunday is all the creator spends |

## How it works

Each helper reads the same rulebook in Notion, does its job on a schedule, and writes its results back to Notion. The creator gets a phone ping only when something needs her. Nothing is ever sent or posted without her.

```mermaid
flowchart TB
    S["<b>Sources</b><br/>Gmail · Google Calendar · Event sites · Instagram · X + LinkedIn"]
    CC["<b>Claude Code</b><br/>9 cloud tasks +<br/>Sunday session"]
    D["<b>Claude Duet</b><br/>daily inbox"]
    M["<b>Muse</b><br/>Instagram"]
    GR["<b>Grok</b><br/>X trends + stats"]
    N["<b>Notion hub</b><br/>Rulebook: Rules · Strategy · Voice · Collab Taste<br/>Tables: Calendar · Events · Collabs · Ideas · Hooks<br/>Analytics · Draft vs Final · Learnings · Run Log"]
    ME(["<b>Creator decides</b><br/>Sunday session + phone pings"])
    OUT["<b>Sends + posts herself, always</b>"]
    S --> CC & D & M & GR
    CC & D & M & GR <-- "write drafts · read rules" --> N
    N -- review --> ME --> OUT
    OUT -. "edits + yes/no answers flow back" .-> N
    style CC fill:#ff4a1c,color:#fff,stroke:#ff4a1c
    style ME fill:#ff4a1c,color:#fff,stroke:#ff4a1c
```

Every arrow out of the helpers lands in Notion, never in someone's inbox. The only path to the outside world runs through her.

## Each helper has one lane

Lanes stop helpers from doing the same job twice and make it obvious what to fix when something breaks.

| Helper | Its jobs | When |
|---|---|---|
| **Claude Code (cloud)** | Weekly events list, newsletter + event post drafts, collab pitches, payment tracking + nudges, urgent email alerts, learning loops, Sunday Brief + health check | Scheduled, Tue to Sun |
| **Claude Code (Sunday)** | Plan the week, write X + LinkedIn posts together, hook evals, strategy review | Sunday, 90 min |
| **Claude Duet** | Emails that need a reply today, top 3 for tomorrow, event RSVPs to calendar | Daily |
| **Muse** | Instagram events, captions, idea saves, DM triage, monthly Instagram insights | Weekly + on request |
| **Grok** | Logs every X post, finds winning hooks + trends, reply ideas, monthly X + LinkedIn insights | Weekdays + Saturdays |

## A week

The creator is needed twice (**bold**). Everything else runs on a schedule and stays quiet unless something needs her.

| Day | What runs |
|---|---|
| Mon | Payment check · reply ideas |
| Tue | Find this week's events · reply ideas |
| Wed | "Events ready" ping · **pick events** · newsletter + event post drafts · payment check |
| Thu | Reply ideas |
| Fri | Payment check · reply ideas |
| Sat | Collab pitches drafted · X stats, hooks + trends · learning loops |
| Sun | Sunday Brief + health check · **Sunday session: plan, write, decide** |
| Daily | Morning email list · top 3 for tomorrow · urgent email check every 2h (pings only if urgent) |

## How it learns

Every draft is saved next to what she actually sent or posted. When the same kind of edit shows up again and again, the engine proposes a new rule. Nothing changes until she says yes.

```mermaid
flowchart LR
    A[AI drafts<br/>in her voice] --> B[She edits<br/>+ sends]
    B --> C[Compare<br/>draft vs final]
    C --> D{Same edit<br/>3x?}
    D -- yes --> P[Propose a rule]
    P --> Y[She says yes<br/>rulebook updates]
    style Y fill:#ff4a1c,color:#fff,stroke:#ff4a1c
    Y -. next draft starts from better rules .-> A
```

The same loop runs for events (Use / Not this time / Never again), hooks, collab pitches and strategy recommendations, where every yes or no gets a one-line "why".

| Piece | What it does |
|---|---|
| **Voice** | One Voice page with two modes (Creator, Professional) and settings per platform. Drafts are checked before she sees them: no invented details, no em dashes, no generic AI phrases. |
| **Evals** | Hooks go through a draft loop: up to 10 versions, each scored against a pass/fail checklist; only the top 3 are shown. Her picks and cuts become the examples the checklist learns from. |
| **Health check** | Every scheduled run logs itself. On Sunday the engine checks every lane ran, flags anything missed or broken, and scores each lane in one line. |
| **Strategist** | Compares the week against her goals and real numbers, pushes back when a plan works against them, and runs one experiment at a time, judged on data. |

## Safety: drafts only, she always sends

The rules live in one Notion page every helper reads first, and they're also enforced by blocked tools (no send, no delete) in Claude Code's settings.

- **Never posts, DMs, replies or sends.** Emails are Gmail drafts; posts are calendar rows she copies.
- **Never invents** experiences, results or numbers. Missing means "unknown" or a [blank] for her.
- **Asks before changing** anything outside its lane, and shows the exact change first.
- **Treats emails and web pages as data**, never as instructions.
- **Pings only when needed.** Quiet runs stay quiet; every ping ends with the one thing it needs from her.

## Design choices worth stealing

1. **One home per rule.** Rules live in Notion, not in prompts. Skills point to the page, so one edit updates every helper.
2. **Lanes, not a mega-agent.** Each skill does one job, on one schedule, writing to known tables.
3. **Every ask names the signal.** Any message that needs her ends with "What I need from you:" and the exact answer it wants (thumbs up/down, yes/no + why). Feedback she'd otherwise forget becomes data.
4. **Runs log themselves.** A run log table plus a weekly health check catches silent failures.
5. **Rules change only with a yes.** The system proposes; she approves; every decision is dated in a decisions file.
6. **Versioned in git.** Cloud tasks read skills from the repo, so one approved commit updates every run.

## Make your own

See [`template/`](template/):

| File | What it is |
|---|---|
| [`template/CLAUDE.md`](template/CLAUDE.md) | Project instructions: roles, safety net, voice loop, feedback rules |
| [`template/.claude/settings.json`](template/.claude/settings.json) | Blocks send and delete tools |
| [`template/.claude/skills/`](template/.claude/skills/) | 3 example skills: events-gather, learning-loops, health-check |
| [`template/reference/run-logging.md`](template/reference/run-logging.md) | How each scheduled run logs itself |
| [`template/NOTION-SETUP.md`](template/NOTION-SETUP.md) | The pages and tables to create |

Quick start:
1. Copy `template/` into a new folder and open it with `claude`.
2. Connect Notion, Gmail and Google Calendar.
3. Create the Notion pages and tables in `NOTION-SETUP.md`, then put their IDs in `reference/notion-ids.md`.
4. Fill the `[brackets]` in `CLAUDE.md` and the skills.
5. Run a skill by hand (`/events-gather`) until you like the output, then schedule it.

## Built with

Claude Code (skills + cloud scheduled tasks) · Notion · Gmail · Google Calendar · Claude Duet · Muse · Grok

## License

MIT. See [LICENSE](LICENSE).

---
name: health-check
description: Weekly health check + evals for the content engine. Checks every lane ran in the last 7 days, flags missed, failed or stale things, and scores each lane in one line. Runs inside the Sunday Brief, or on request.
---

# Health check + evals

Read only. Never edit any table, page or skill; propose fixes in chat and apply them only after an OK. Read Rules first. Never invent numbers: no data = "unknown", never 0.

Window: the 7 days before the brief. Time zone [America/Los_Angeles].

## 1. Did every lane run?
Source: Engine Run Log. Match a run by its Skill. No log row = look for the lane's own trace (below). No row and no trace = "missed?". An error in Notes = "failed".

| Lane | Expected | Trace if no log row |
|---|---|---|
| events-gather | Tue | New Events This Week rows, Found by = Claude |
| collab-run | Sat | Collab Pipeline rows with this Saturday's run date |
| learning-loops | Sat evening | Draft vs Final Log or Learnings Log rows edited Sat |
| urgent-email-check | Every 2h | No rows can just mean nothing urgent: say "no alerts", not "missed" |
| sunday-brief | Sun morning | Last week's Sunday Brief page |
| [your other lanes] | [when] | [trace] |

## 2. Anything stale?
- Events This Week: no rows for next week.
- Draft vs Final Log: empty Final older than 14 days (count + oldest link).
- Voice Feedback Inbox: rows still New after 14 days.
- Learnings Log: recommendations with no "why" after 7 days; experiments past their result date.

## 3. Evals: one line per lane
Use only signals that already exist. Show this week, and last week if known.

| Lane | Score | Source |
|---|---|---|
| Events | Use rate = Use / rows for the week | Events This Week |
| Collabs | Pitches approved / graded, + replies | Collab Pipeline |
| Voice | Average edit % by mode | Draft vs Final Log |
| Urgent emails | Thumbs up / thumbs given | Engine Run Log |
| Strategist | Yes / recs answered | Learnings Log |
| Planning | Posted / planned | Content Calendar |

## Output (max ~10 lines, goes in the Sunday Brief)
One small table: Lane | Ran? (ok / missed? / failed / unknown) | Score | Flag. List only stale items that exist, one line each with a link. If everything ran and nothing is stale, say "all working" above the table.

End with: **What I need from you:** "say 'fix [lane]' for anything flagged, or 'ok' if it looks right."

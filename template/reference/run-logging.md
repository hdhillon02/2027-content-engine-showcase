# Run logging (every scheduled task)

At the END of every scheduled run (success, nothing to do, or failure), add one row to the Engine Run Log table:

| Field | Value |
|---|---|
| Run | "<skill name> <YYYY-MM-DD>" |
| Date | today (your time zone) |
| Skill | the skill name exactly |
| NEEDS INPUT flags | how many things need you (0 if none) |
| Errors caught | how many things failed or were skipped because of an error (0 if none) |
| Notes | one line: "OK: <what was done>" or "FAILED: <what broke>" or "NOTHING TO DO: <why>" |

Never skip the row, even when there's nothing to do: the health check uses it to prove the task ran. (Exception: a frequent task like an urgent email check can log only alerts and failures.)

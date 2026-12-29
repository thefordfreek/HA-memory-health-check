---
name: memory-health-check
description: "Check built-in memory usage on new sessions; alert at 90%."
version: 1.0.0
---

# Memory Health Check

On starting a new session, check both memory files and alert the user if either exceeds 90% full.

## Steps
1. Run `wc -c $HERMES_HOME/memories/MEMORY.md $HERMES_HOME/memories/USER.md` (or equivalent Windows path)
2. Calculate percentage against each file's char limit from config.yaml
3. If MEMORY.md > 90%: alert user and suggest pruning/staleness review
4. If USER.md > 90%: alert user and suggest trimming user profile entries
5. If both under 80%: no message needed (quiet)
6. Log result in memory as a checkpoint so future runs know where things stood

## Defaults
- MEMORY.md limit: 4400 chars (doubled from 2200 on 2026-12-29)
- USER.md limit: 2750 chars (doubled from 1375 on 2026-12-29)
- Alert threshold: 90%

## When to skip
- Skip if the user explicitly says "don't check memory" or just did a recent check.
- Skip on very short, single-turn interactions where the alert adds noise.

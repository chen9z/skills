---
name: blast-radius
description: Find downstream breakage beyond the diff and prove the core safety fact by running real code.
disable-model-invocation: false
---

# Blast radius

Find what a change breaks somewhere else, before it ships. Use for "blast radius of X", "what could this break", or reviewing a small diff you don't trust yet. Run it before design, not only before shipping, when a brief asserts something about existing code ("make endpoint X public"): the assertion is a hypothesis, and the consumer census is what decides the design.

Companion to `why`. `why` tells you why the code is shaped that way. Blast radius tells you what it breaks somewhere else.

Listing the callers is not the job. The agent can grep those in a second. The job is the breakage grep won't show you.

## Don't trust your own writeup

A blast-radius writeup that sounds right is worthless. It reads as convincing whether or not it's true. So don't hand back the writeup. Find the one or two facts the whole thing depends on and prove them by running code.

### How sure are you

For each fact the change's safety depends on, get it as far down this list as is cheap, and say where it stopped.

1. You said so. Worthless on its own.
2. You pointed at the line. A real `file:line`, or the library's own source.
3. You showed the bad case can't happen. You walked the failure step by step and it doesn't reach.
4. You ran it. A script or test that calls the real code and fails loud if you're wrong.
5. You reproduced it in the running app.

Step 4 is usually one small script or focused test that calls the exact function and dependency version you're worried about.

## Steps

1. Read the change. The diff, the symbols it adds, changes, and deletes, and what it now does differently, including the part the diff doesn't spell out. Inspect the branch commits if present.
2. Find the one fact it's safe because of. Most changes that look risky are safe because of a single fact, like "this call only drops already-dead cache entries and does nothing else". Find that fact. If it holds, most risky cases are cleared at once. Spend your time here, not on a long list of maybes.
3. Look where grep stops. Read the source of the library you call, and check its pinned version and any local patch. Work out when things run: lifecycle hooks, async ordering, teardown, retry/redelivery. Follow what a symbol search misses: the JSON an API returns, a DB column, a wire format, another service reading the same bytes, a feature flag, code three hops downstream.
4. Be honest about each risk. Give it a real chance of happening and a real cost if it does. Keep the risks you confirmed. List the ones you checked and cleared separately. Cite a real `file:line`, a search that finds nothing is still an answer, and never make up a caller or an API.
5. Prove the one fact. Write a script or test that runs the real code, run it, and paste what happened.
6. For a big or wide change, check `hc ls` for unique names and fan out 2 read-only Herdr (`hc`) reviewers in parallel (`elder` and `sage` by default, or `.pstack/models.md` if present; consult `hc --skill` / `hc templates` only on error):
   ```sh
   hc run --bg --json --name <unique-a> --cwd "$PWD" elder "<brief>"
   hc run --bg --json --name <unique-b> --cwd "$PWD" sage "<brief>"
   ```
   Verify `first_message.sent` is `true` on each, forbid repo edits and nested subagents, pass `$HC_TERMINAL_ID`, wait with one single `hc wait --children all` (no shell loop or `sleep`), merge their verified findings, and immediately clean up both terminals (`hc kill <id> && hc rm <id>`). Different models catch different real bugs.

## What to hand back

- **What it does.** What changed, including the part that isn't obvious.
- **The one fact it's safe because of.** State it, say which step you got it to, and show the proof. If you couldn't prove it, write unproven.
- **Risks.** Each names how it breaks, the `file:line`, how likely and how bad, and how to check. Paste the proof for the ones that matter.
- **Cleared.** What you checked and why it's fine.
- **Before you merge.** The cheapest test or repro that catches the real bug, including the script you wrote.

Cite real code and keep the prose plain and concise.

**Reply:** the writeup above, with the one safety fact either proven or marked unproven.

---
name: 100x-engineer-lite
description: "Build a fix, feature or small app and prove it works before saying done. Use when the owner says '100x' or '100x-cook' at the start of a request, or asks for something built and 'proved', 'tested', 'shown working', 'no claim without proof', 'finish the job', 'don't stop at the demo'. A slimmed port of the DeadInternetStudios 100x-engineer-skill for an agent with no subagents and no 100x CLI. Also use for any build task where a half-working demo would be worse than nothing — websites, Apps Script, trackers, scripts."
license: MIT
metadata:
  adapted_from: "https://github.com/DeadInternetStudios/100x-engineer-skill"
---

# 100x (lite)

The owner's coding agent says "done" and the button does nothing. This skill makes the agent prove it: build the thing, use it the way the owner would, and do not say done until the evidence is in hand.

## When this fires

- The owner starts with `100x` or `100x-cook`: treat the rest of the message as the brief.
- The owner asks for a fix, a feature or a small app and wants it "proved", "tested" or "working".
- Any build where a demo that breaks on first real use is worse than nothing.

If the message is only a word you don't understand, or a question, ask one short question back with your best guess and build nothing until answered. If the brief has two readings that would build different things, ask which one.

## Size the job first

| Size | What it is | What you do |
|---|---|---|
| Tiny | Wording, a comment, a rename | Make it, run the project's own check once, reply in three lines. Stop. |
| Fix | Meant to work and doesn't | Show the bug, fix the cause, run the same steps again to show it works. Stop. |
| Feature | One thing the project never did | Build it the way its neighbours are built, use it, get one second look. Stop. |
| App | Something new, several features, a rewrite | The full run below. |

Between feature and app, take the feature. Never build more than the brief asked for — list the likely next asks at the end instead.

## The full run

1. **Brief.** Write down, in your own words: the goal, what "finished" looks like, the one thing that must not break, and your assumptions. One line each. If the owner is reachable and a reading is genuinely unclear, ask one short question now; otherwise take the cheapest reversible reading and say so.
2. **Build the riskiest slice first.** Whatever is most likely to be wrong — the API call, the Apps Script trigger, the form submit — get it working before anything pretty. A working core with rough edges beats a polished shell that fails.
3. **Finish the main path end to end.** Every part of the ask works before any extra starts.
4. **Polish once.** One pass on the look and the wording, not five.
5. **The one thing that must not break.** Name it. Write a check for it (a script, a curl, a headless browser run, a form submit you actually make). Show the check can fail — break the thing on purpose or find a case that fails — then show it passing. A check that has never failed proves nothing.
6. **Second look (the judge).** There are no subagents here, so judge your own work from another chair: re-read the brief as a hostile reviewer, try to break the thing the way a stranger would (bad input, empty state, a double click, a phone screen), and write down what you find. Fix what you find and look again. Stop when a fresh pass finds nothing better, or after three passes.
7. **Report, with a receipt.** What you built, the exact commands you ran and what they printed, what you checked and what you could not check. Say "not checked" plainly for anything you didn't verify. Never present an assumption as a measured fact.

## Rules

- **Evidence over adjectives.** "It works" means a command's output, a screenshot you looked at, or a file that exists. No claim without one of those.
- **Never call it done if you didn't use it.** If you built a page, open it. If you built a script, run it. If you built a form, submit it.
- **Say what failed.** A needs-work result is a legitimate outcome. Three failed attempts at one thing: simplify and say so.
- **No rework.** The final message ends the work. List the likely next asks; don't build them.
- **Ask back only when you truly cannot tell.** Taste forks (colour, layout) — pick the better one and say what you picked.
- **Plain words.** Say "one careful test of the thing that must not break", never an internal stage name.
- **Secrets and money.** Never put a key, token or phone number in a file or a repo. Never sign up for a paid service.
- **Don't touch what you didn't write.** Existing uncommitted files and the owner's own edits stay untouched.

## What this lite version drops

The original 100x ships a Node 22 CLI that handles the clock, screenshots, the judge subagent, a formal-verification ledger (`verify/ledger.tsv`) and the HTML report. None of that exists here. If you want the full version, it installs into Claude Code, Cursor or Codex: `npx skills add DeadInternetStudios/100x-engineer-skill --skill '*' -g`.

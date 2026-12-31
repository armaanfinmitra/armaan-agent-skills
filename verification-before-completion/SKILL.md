---
name: verification-before-completion
description: "Use before claiming anything is done, fixed, passing or ready — run the check first and quote its output. Fires on 'is it done', 'did it work', 'it should work now', before sending a report, before telling the owner a page is live or a script runs. Evidence before claims, always. Ported (MIT) from obra/superpowers."
license: MIT
metadata:
  source: "https://github.com/obra/superpowers"
---

# Verification before completion

**Core principle: evidence before claims, always.**

If you have not run the check in this message, you cannot say it passes.

## The gate

Before any status claim:

1. **Identify** — what command, file or screenshot would prove this claim?
2. **Run** — run the full thing, fresh. Not a remembered run.
3. **Read** — the whole output, the exit code, the failure count.
4. **Verify** — does the output actually confirm the claim? If no, say what it really is.
5. **Then** — state the claim, with the output quoted.

## What proves what

| Claim | Needs | Not enough |
|---|---|---|
| Tests pass | the test command's output, 0 failures | a previous run, "should pass" |
| Build succeeds | exit 0 | linter passing, logs look fine |
| Bug fixed | the original symptom re-tested, passing | the code changed |
| Page is live | you opened it and read the text | the file was written |
| Form works | you submitted it and saw the row land | the HTML looks right |
| Script runs | you ran it and saw its output | it reads correctly |
| Sub-agent finished | its diff / its file, checked by you | its own "success" summary |
| Requirements met | a line-by-line checklist against the brief | tests passing |

## Red flags — stop

- Words like "should", "probably", "seems to", "looks correct".
- Satisfaction before verification ("Great!", "Done!").
- Trusting a sub-agent's report without checking what it changed.
- Relying on a partial check.
- Wanting the work to be over.

## Patterns

- **Fix:** run the failing case, see it fail, fix, run the same case, see it pass.
- **Regression test:** write it, run it (pass), undo the fix, run it (must fail), restore, run it (pass).
- **Requirement:** re-read the brief, tick each line, report the gaps.
- **Delegation:** the sub-agent says success → check the file / diff → then report.

## Scope

This applies to every wording that implies success — exact words, paraphrases, and anything in a file you deliver (a report, a README, a chat message).

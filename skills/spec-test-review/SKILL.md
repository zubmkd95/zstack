---
name: "spec-test-review"
description: "Guide writing a new script or small program step by step: spec, grill the spec, tests first, code, commit, then code review. Use when starting new code."
---

# Spec → Grill → Tests → Code → Commit → Review

Walk the user through building new code with this workflow, ONE step at a time. The user wants things explained simply, in plain words and short sentences.

## How to run this workflow

- Do one step, show the result, then STOP and ask "Ready for the next step?" before moving on.
- At the start of each step, say in one or two sentences what the step is and why it matters.
- At the end of each step, say what the user should see (files, test results, commits).
- Keep a short checklist of the steps and tick them off as you go.
- If a helper skill named below is installed, use it. If it is not, do that step yourself using the fallback described here.

## Windows, PowerShell and WSL

- At the start, check which system and shell the user is on (Windows PowerShell, WSL/Linux, or Mac). If unsure, ask.
- Prefer running setup and git commands yourself, so the user doesn't have to type them.
- When the user must type a command, give it for THEIR shell. Never give bash-only commands (`source`, `printf`, `export`) to a PowerShell user.
- Common PowerShell versions:
    - Activate venv: `.venv\Scripts\Activate.ps1` (not `source .venv/bin/activate`)
    - If that fails with "running scripts is disabled": `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`
    - Make .gitignore: `Set-Content .gitignore ".venv/", "__pycache__/", ".env"` (not `printf`)
    - Set an environment variable: `$env:NAME = "value"` (not `export`)
    - Delete a folder: `Remove-Item -Recurse -Force <folder>` (not `rm -rf`)

## Code style (always follow)

- Loops use a count variable or a while loop (for example `count = retries`, `while count > 0:`, `count = count - 1`), not `for ... in range(...)`.
- Update variables the long way: `wait = wait * 2`, not `wait *= 2`.
- Secrets come from environment variables, never hard-coded, never printed.
- Keep TLS certificate checking on. Add timeouts to network calls.

## Step 0: Setup

1. Ask the user what they want to build, in one or two sentences.
2. Check whether the folder, or any folder above it, is already a git repo (`git rev-parse --show-toplevel`).
    - If it is: use that repo. Do NOT run `git init` inside it, because a repo inside another repo causes confusion. Put the new code in a subfolder and tell the user which repo they are in.
    - If it is not: offer to run `git init -b main`.
    - Check `git status` is clean before starting. If not, ask the user to commit or stash first.
    - Find the real main branch name (`main` or `master`) and use it everywhere.
3. Make sure there is a `.gitignore` (include `.env`, `.venv/`, `__pycache__/` for Python).
4. Make sure there is at least one commit on `main` as the starting point. If not, commit the `.gitignore` as "Starting point".
5. Create a work branch: `git switch -c <short-name>`.
6. Record the starting point (the branch `main`, or the commit hash) and tell the user: "The review at the end will check everything after this point."
7. For Python, check for a venv and pytest; offer to set them up.

## Step 1: Spec

Write `SPEC.md` with the user. Keep it to one screen. Sections:

- **Goal**: one or two sentences.
- **Inputs**: what goes in, and where secrets come from.
- **Must do**: numbered, testable lines.
- **Errors**: what happens when things fail (message + exit code).
- **Safety**: read-only or not, TLS on, never print secrets.
- **Out of scope**: things deliberately not done.
- **Code style**: copy the code style rules above.

Ask the user to confirm the spec, then commit it as "Add spec". Do not write code in this step.

## Step 1b: Grill the spec

Use the **grill-me** skill (or **grilling** / **grill-with-docs** if that is what is installed) on `SPEC.md`.

Fallback if none is installed: act as a tough senior engineer. Ask ONE question at a time about gaps, edge cases, failures and safety. Wait for the user's answer before the next question.

Rules:
- Never answer your own questions. The user answers.
- "Not doing that" is a fine answer: add it under Out of scope.
- Aim for about 10 minutes. Stop when the user says "done".

Then list the agreed changes, update `SPEC.md`, and commit as "Refine spec after grilling".

## Step 2: Tests first (red)

Use the **tdd** or **test-driven-development** skill if installed.

Fallback: write tests only, one test per testable line in the spec. Do NOT write the real code yet.
- Fake all network and API calls (for Python, `unittest.mock`). Never call a real server in tests.
- Include failure cases (bad login, missing environment variable, server error).
- Run the tests and show they fail. Explain that failing now is expected ("red").

Ask the user to read the tests and check each one matches a spec line.

## Step 3: Code (green)

Write just enough code to make the tests pass, following SPEC.md and the code style rules.
- Do NOT change the tests to make them pass. If a test seems wrong, stop and explain why to the user.
- Run the tests and show they all pass ("green").
- Explain the main part of the code in plain words, so the user can explain it themselves.

## Step 4: Commit

Make separate commits so the history tells the story:
1. The tests: "Add tests for <feature>"
2. The code: "<what the code does>"

Show `git log --oneline <starting point>..HEAD`. Remind the user the review only sees committed work.

## Step 5: Review

Use the **code-review** skill (or **requesting-code-review**) on the changes since the starting point, with `SPEC.md` as the spec.

Fallback: start a fresh sub-agent that has NOT seen the code being written. Give it `git diff <starting point>...HEAD`, `git log <starting point>..HEAD` and `SPEC.md`, and ask it to:
- Check each spec line: done, missing or wrong.
- Find spec lines with no test.
- Find safety problems (secrets printed, TLS off, anything that writes or deletes).
- Check the code style rules.
- List findings, most serious first, without changing code.

Show the findings to the user. For each one they accept:
1. Fix it (add a test first if it is missing behaviour).
2. Run the tests: all must pass.
3. Commit with a clear message, like "Fix: <what>".

If the user disagrees with a finding, write down their reason. Re-run the review until it is clean or the user is happy.

## Finish

Give a short wrap-up:
- What was built, in one sentence.
- The commit list.
- One sentence the user could use to explain this process in a job interview.
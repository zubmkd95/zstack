---
name: "spec-test-review-debug"
description: "Like spec-test-review, but with optional real output (from devices, APIs, commands or logs) for tests and a final step that turns pasted bug logs into failing tests and fixes. Use when building scripts that talk to devices, APIs or other systems."
---

# Spec → Grill → Tests → Code → Commit → Review → Debug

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

## Keeping secrets away from Claude (always follow)

Anything Claude sees goes into the conversation. Claude only needs the NAMES of secrets, never the values.

- Never ask the user for a password, key or token in chat. If they paste one anyway, tell them it is now in the conversation and they should change (rotate) it.
- Never read `.env` or any secrets file, and never run commands that print secrets (`cat .env`, `env`, `printenv`, `echo $SECRET`).
- The user fills in `.env` themselves, in their own editor.
- When running the script, only show its normal output. If output would show a secret, stop and fix the code so it doesn't.

## Step 0: Setup

1. Ask the user what they want to build, in one or two sentences.
2. Check whether the folder, or any folder above it, is already a git repo (`git rev-parse --show-toplevel`).
    - If it is: use that repo. Do NOT run `git init` inside it, because a repo inside another repo causes confusion. Put the new code in a subfolder and tell the user which repo they are in.
    - If it is not: offer to run `git init -b main`.
    - Check `git status` is clean before starting. If not, ask the user to commit or stash first.
    - Find the real main branch name (`main` or `master`) and use it everywhere.
3. Make sure there is a `.gitignore` (include `.env`, `.venv/`, `__pycache__/` for Python).
    - Create `.claude/settings.json` (or add to it if it exists, keeping any rules already there) so Claude Code can't open secret files:
      ```json
      { "permissions": { "deny": ["Read(./.env)", "Read(**/.env)"] } }
      ```
      Tell the user this blocks Claude's file reading, but not shell commands, which is why the secrets rules above still apply.
    - If the script will need secrets: create `.env.example` with the variable names and empty values, and commit it. Tell the user to copy it to `.env` and fill in the real values in their own editor, not in the chat. Suggest lab or read-only credentials while building and testing.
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

### Optional: real output

Real output means whatever the script reads from the outside world: output from a network device, a JSON response from an API, the result of a command, or lines from a log file.

Before writing tests, ask the user: "Do you want to use real output for the tests (from a device, API, command or log)? You can skip this and I'll write sample output myself."

- If they skip: carry on as below. Write the fake replies yourself, and add a comment in the test file saying they are made-up samples, not real output.
- If yes:
    1. Tell them exactly how to get it. For example: run `show snmp-server` on a switch, run `curl -s <url>` against an API, run `df -h`, or copy a few lines from the log file.
    2. Ask them to replace secrets with `<REDACTED>` themselves BEFORE pasting (passwords, API keys, tokens, cookies, SNMP community strings, SNMPv3 auth/priv phrases, private keys), because anything pasted is already seen by Claude. Then ask them to paste it.
    3. Before saving, check again for secrets and replace any you find with `<REDACTED>`. If you find one, tell the user it was in the chat and they should change (rotate) it.
    4. Save each output as a file under `tests/samples/`, named by source and what it is (for example `tests/samples/5400R_show_snmp-server.txt` or `tests/samples/github_api_list_repos.json`).
    5. The tests read these files as the fake reply.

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

## Step 6: Bugs from real runs (optional)

Ask: "Have you run it for real yet? Any bugs, errors or odd output? Paste the error log or the output here, or say 'none' to finish. Before pasting, replace any passwords, keys, tokens or community strings with `<REDACTED>`."

- If none: go to Finish.
- If they paste something, for each bug:
    1. Explain in plain words what went wrong.
    2. If the bug shows a case the spec missed, update `SPEC.md` first and commit as "Update spec: <case>".
    3. Remove secrets from the pasted output (same rules as Step 2), then save it under `tests/samples/` with a clear name (for example `5400R_new_firmware_blank_line.txt` or `api_empty_list_response.json`).
    4. Write a new test that uses this output and reproduces the bug. Run it and show it fails (red). Explain that this proves the bug is caught.
    5. Fix the code. Do NOT change the new test to make it pass. Run all tests: all must pass (green).
    6. Commit the test and the fix: "Add test for <bug>" then "Fix: <bug>".
    7. Ask again if there are more bugs.
- If the pasted log is not enough to reproduce the bug, ask for more detail and say exactly what to run (for example `ansible-playbook -vvv`, Netmiko's `session_log`, `curl -v` for an API, or running the script with logging set to DEBUG).

## Finish

Give a short wrap-up:
- What was built, in one sentence.
- The commit list.
- Any bugs found in real runs, and the tests added for them.

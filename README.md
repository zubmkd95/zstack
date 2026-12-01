# zstack

My Claude skills for writing code in a careful, checkable way.

## Skills

| Skill | What it does |
| --- | --- |
| [spec-test-review](skills/spec-test-review/SKILL.md) | Walks you through new code one step at a time: spec → grill the spec → tests first → code → commit → code review. |
| [spec-test-review-debug](skills/spec-test-review-debug/SKILL.md) | Same workflow, plus optional real output (from devices, APIs, commands or logs) for the tests and a final debug step that turns real bugs into tests. |

## spec-test-review

The idea: don't just write a script, prove it does what it should and nothing more.

1. **Spec**: write down what the code must do, must not do, and how it handles errors.
2. **Grill**: get asked hard questions about the spec to find gaps before building.
3. **Tests**: write tests first, against a fake API, so they fail ("red").
4. **Code**: write just enough code to make the tests pass ("green").
5. **Commit**: separate commits for spec, tests and code, so the history tells the story.
6. **Review**: a fresh reviewer checks the changes against the spec, the tests and safety rules.

It uses other skills when they're installed (grill-me, tdd, code-review) and has a built-in fallback for each step when they aren't.

## spec-test-review-debug

Everything in spec-test-review, with two additions for scripts that talk to the outside world (network devices, APIs, commands, log files):

- **Real output (optional)**: before writing tests, paste real output, for example a switch's `show snmp-server`, a JSON response from an API, or a few log lines. Secrets are removed and it's saved under `tests/samples/`, so the tests check against what real systems actually send back. Skip it and the skill writes sample output itself, like spec-test-review.
- **Debug step at the end (optional)**: paste error logs or output from a real run. Each bug becomes a failing test first ("red"), then gets fixed ("green"), then committed. Every bug becomes a test, so it can only happen once.
- **Secrets stay away from Claude**: Claude only uses secret names, never values. It sets up `.env.example`, blocks itself from reading `.env`, and asks you to redact secrets before pasting any output.

## Install (Claude Code)

Copy the skill folder(s) into your Claude Code skills folder:

```bash
mkdir -p ~/.claude/skills
cp -r skills/spec-test-review ~/.claude/skills/
cp -r skills/spec-test-review-debug ~/.claude/skills/
```

Then in Claude Code, type:

```text
/spec-test-review
/spec-test-review-debug
```

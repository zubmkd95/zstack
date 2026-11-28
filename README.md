# zstack

My Claude skills for writing code in a careful, checkable way.

## Skills

| Skill | What it does |
| --- | --- |
| [spec-test-review](skills/spec-test-review/SKILL.md) | Walks you through new code one step at a time: spec → grill the spec → tests first → code → commit → code review. |

## spec-test-review

The idea: don't just write a script, prove it does what it should and nothing more.

1. **Spec**: write down what the code must do, must not do, and how it handles errors.
2. **Grill**: get asked hard questions about the spec to find gaps before building.
3. **Tests**: write tests first, against a fake API, so they fail ("red").
4. **Code**: write just enough code to make the tests pass ("green").
5. **Commit**: separate commits for spec, tests and code, so the history tells the story.
6. **Review**: a fresh reviewer checks the changes against the spec, the tests and safety rules.

It uses other skills when they're installed (grill-me, tdd, code-review) and has a built-in fallback for each step when they aren't.

## Install (Claude Code)

Copy the skill folder into your Claude Code skills folder:

```bash
mkdir -p ~/.claude/skills
cp -r skills/spec-test-review ~/.claude/skills/
```

Then in Claude Code, type:

```text
/spec-test-review
```

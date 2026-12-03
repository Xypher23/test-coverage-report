# Test Coverage Audit

A set of instructions that lets an AI coding assistant check which of the 12 software test types a project actually uses. It works in any language or framework. The assistant reads your test code, test configs, and CI pipelines, then reports each test type as PRESENT, PARTIAL, or MISSING, with evidence.

The instructions are plain Markdown, so they work with Claude, Cursor, GitHub Copilot, Windsurf, Aider, Cline, Continue, and other AI coding tools.

## The 12 test types

1. **Unit:** tests one function or class in isolation.
2. **Integration:** tests that parts work together, with real dependencies.
3. **End-to-End:** drives the whole system through a real user path.
4. **Smoke:** a quick check that the system starts and responds after a deploy.
5. **Regression:** re-runs tests for past bugs so they stay fixed.
6. **Load:** checks behavior under expected normal traffic.
7. **Stress:** pushes beyond normal capacity to find the breaking point.
8. **Security:** tries to break the system with injection, XSS, auth bypass, and similar.
9. **Contract:** checks that APIs and their consumers agree on request and response shapes.
10. **Snapshot:** compares output against a saved baseline to catch unexpected changes.
11. **Property-based:** generates many random inputs and checks that invariants hold.
12. **Mutation:** breaks the code on purpose to confirm the tests catch it.

## What's in this repository

- `SKILL.md`: the full audit instructions. This is the file your AI tool reads.
- `README.md`: this file, for people.

## Setup by tool

Each tool loads instructions from a different place. Copy `SKILL.md` into the location your tool uses. Tool locations change over time, so check the tool's documentation if a path doesn't work.

**Claude Code:** place the folder in `~/.claude/skills/test-coverage-audit/` for all projects, or `.claude/skills/test-coverage-audit/` inside one project. Claude loads it automatically when you ask about test coverage.

**Cursor:** copy `SKILL.md` to `.cursor/rules/test-coverage-audit.mdc`. Add a `description` line at the top so Cursor knows when to apply it, or reference the rule in chat with `@test-coverage-audit`.

**GitHub Copilot:** append the contents of `SKILL.md` to `.github/copilot-instructions.md` in your repository.

**Windsurf:** copy `SKILL.md` to `.windsurf/rules/test-coverage-audit.md`.

**Cline:** copy `SKILL.md` to `.clinerules/test-coverage-audit.md`.

**Continue:** copy `SKILL.md` to `.continue/rules/test-coverage-audit.md`.

**Aider:** copy `SKILL.md` to `CONVENTIONS.md`, or run `aider --read SKILL.md`.

**Other tools:** if your tool supports custom instructions, project rules, or a system prompt, paste the contents of `SKILL.md` there. If it doesn't, attach the file to your chat.

## Using it

Open your project in your AI tool and ask for a test coverage audit. For example:

- "Which test types does this project have or skip?"
- "Audit the test coverage for this repo."
- "Is our testing complete, or what gaps should we close first?"

The assistant surveys the repository, inventories the tests, classifies them by type, and saves a report named `test-coverage-report.md` in the project root. It also gives a short summary in chat with the top gaps.

Agent-capable tools (Claude Code, Cursor agent mode, Copilot agent mode, Windsurf Cascade, Cline, and Aider) can read the whole project and produce a complete report. Chat-only tools can review test files you paste in, but they can't scan the whole project, so their reports will be less complete.

## Reading the report

Each test type gets one of four statuses:

- **PRESENT:** tests exist for this type and something runs them, with file and folder references.
- **PARTIAL:** the type exists but is narrow, not run in CI, or not enforced. For example, integration tests that only use an in-memory database.
- **MISSING:** no evidence of this type anywhere in the repo.
- **UNCLEAR:** the tests may live outside the repo, such as in a separate QA project or a hosted tool. The report says where to look.

The report also includes quality notes (such as skipped tests), a ranked list of gaps worth closing first, and open questions.

## What it does not do

- **It's read-only.** It doesn't write or modify tests. It can suggest tests for a gap if you ask.
- **It doesn't run your test suite** unless you ask, since tests can need services or change data.
- **It doesn't run load, stress, or security scans** against live systems. It only reads their configs and scripts.
- **It doesn't judge test quality deeply.** It can show that a suite exists and looks substantial, but not whether the tests are good.

## Tips for better results

- For a large monorepo, point the assistant at the service you want audited.
- Mention test suites that live in other repositories, so the assistant marks them UNCLEAR rather than MISSING.
- If your team uses a tool the assistant may not recognize, name it in your request.

## Limitations

The assistant identifies test types from file names, imports, and tool configs. Unusual naming conventions or custom test runners may lead to PARTIAL or UNCLEAR results where a human would classify them quickly. Treat the report as a starting point for a gap discussion.

## License

MIT. See `LICENSE`.

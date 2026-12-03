# Test Coverage Audit

A stack-agnostic skill that checks which of the 12 software test types a project actually uses. It reads test code, test configs, and CI pipelines in any language or framework, then reports whether each type is present, partial, or missing.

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

## What's in this folder

- `SKILL.md`: the instructions Claude follows when it runs the audit.
- `README.md`: this file, for people.

## Installing

Add the `test-coverage-audit` folder to your Claude skills directory, or upload it through your Claude settings if your app supports custom skills. Claude then loads it automatically when you ask about test coverage.

## Using it

Open your project and ask Claude to audit its tests. For example:

- "Which test types does this project have or skip?"
- "Audit the test coverage for this repo."
- "Is our testing complete, or what gaps should we close first?"

Claude surveys the repository, inventories the tests, classifies them by type, and saves a report named `test-coverage-report.md` in the project root. It also gives you a short summary in chat with the top gaps.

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

- Tell Claude which services to audit if the repository is a large monorepo.
- Mention test suites that live in other repositories, so Claude marks them as UNCLEAR rather than MISSING.
- If your team uses a tool Claude may not recognize, name it in your request.

## Limitations

Claude identifies test types from file names, imports, and tool configs. Unusual naming conventions or custom test runners may lead to PARTIAL or UNCLEAR results where a human would classify them quickly. Treat the report as a starting point for a gap discussion.

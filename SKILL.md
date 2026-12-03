---
name: test-coverage-audit
description: Audit any software project's tests against the 12 test types: unit, integration, end-to-end, smoke, regression, load, stress, security, contract, snapshot, property-based, and mutation. Use when the user asks which test types a project has or skips, whether its testing is complete, or wants a test strategy gap analysis. Works for any language, framework, or CI setup. Produces a per-type present/partial/missing report with evidence.
---

# Test Coverage Audit (stack-agnostic)

This skill checks which of the 12 test types a project actually uses. It reads test code, test configs, CI pipelines, and scripts, then looks for evidence of each type in whatever language or framework is present. It never assumes a stack.

## The 12 test types

1. **Unit.** Tests one function or class in isolation. Fast, no network or database.
2. **Integration.** Tests that parts work together, with real dependencies such as a real database, queue, or file system.
3. **End-to-End (E2E).** Drives the whole system through a real user path (browser, app, or full API flow from start to finish).
4. **Smoke.** A quick check that the system starts and its key endpoints respond after a deploy.
5. **Regression.** Re-runs tests for previously fixed bugs so they stay fixed.
6. **Load.** Checks behavior under expected normal traffic.
7. **Stress.** Pushes beyond normal capacity to find the breaking point and how it fails.
8. **Security.** Tries to break the system: injection, XSS, auth bypass, and similar. Includes scanners and penetration-style tests.
9. **Contract.** Verifies that providers and consumers of an API agree on request and response shapes.
10. **Snapshot.** Compares output against a saved baseline, so unexpected changes show up.
11. **Property-based.** Generates many random inputs and checks that invariants always hold.
12. **Mutation.** Deliberately breaks the code and checks that the tests catch it. This tests the tests.

## Procedure

### Step 1: Discover the project

Do not assume a stack. Survey the repository:

- Manifests and build files: `package.json`, `pyproject.toml`, `requirements*.txt`, `go.mod`, `Cargo.toml`, `pom.xml`, `build.gradle*`, `*.csproj`, `Gemfile`, `composer.json`, `mix.exs`, `Makefile`, `CMakeLists.txt`, `Package.swift`, `pubspec.yaml`, `*.sln`.
- Test directories and file patterns: `test/`, `tests/`, `spec/`, `__tests__/`, `*_test.go`, `*Test.java`, `*.test.ts`, `*_spec.rb`, `test_*.py`, `*Tests.cs`, `*.snap`, `e2e/`, `cypress/`, `playwright/`, `load/`, `k6/`, `locust/`, `jmeter/`, `pact/`, `zap/`.
- Test runner and tool configs: `jest.config.*`, `vitest.config.*`, `pytest.ini`, `conftest.py`, `tox.ini`, `karma.conf.*`, `playwright.config.*`, `cypress.config.*`, `.mocharc*`, `phpunit.xml`, `stryker.conf*`, `mutmut`, `pitest`, `hypothesis` imports, `fast-check` imports, `gremlins`.
- CI and automation: `.github/workflows/*`, `.gitlab-ci.yml`, `azure-pipelines.yml`, `Jenkinsfile`, `.circleci/`, `bitbucket-pipelines.yml`, `Makefile` targets, `scripts/` directory, `docker-compose` test services.
- Note the stack and the test runners you found. Record this in the report's Scope section.

If the project has no tests at all, say so. The report is then all MISSING, and that is a valid finding. Do not invent test types.

### Step 2: Inventory the tests

Before judging, list the test files and their count by directory. Note roughly how many tests exist per type. A single file with one smoke test is different from a suite of 400 unit tests, and the report should show that.

### Step 3: Classify each test

Read a sample of tests from each area, and assign each to a type using the signals below. Signals are examples; translate them to the language in front of you.

**1. Unit**
- Test files that import one module and mock its dependencies.
- Heavy use of mocks, stubs, fakes, or test doubles around a single unit.
- No network, database, or file system calls in the test body.

**2. Integration**
- Tests that start a real database (Testcontainers, docker-compose test services, in-memory engines like H2 or SQLite used as a stand-in, which count as partial), a real queue, or a real HTTP server, and exercise several layers together.
- Tests that call a repository or service layer against a real data store.
- Note: an in-memory database counts as "partial" because it differs from production.

**3. End-to-End**
- Browser automation: Playwright, Cypress, Selenium, Puppeteer, WebdriverIO, Detox, Appium, XCUITest, Espresso.
- Full user flows: sign up, log in, purchase, checkout, with assertions on the final state.
- Scripts that call the deployed API through a complete workflow, not single endpoints.

**4. Smoke**
- Tests tagged `smoke`, or a short suite run after deploy.
- Health check calls (`/health`, `/healthz`, `/status`, `/ping`) asserted in CI or deploy scripts.
- A small set of critical-path checks that run in seconds.

**5. Regression**
- Tests whose names or comments reference a bug number, issue, or ticket (`regression`, `issue-123`, `bug_fix`, a comment such as "was broken before").
- A suite run on every change that covers previously broken behavior.
- Note: a full test suite that runs on every commit also protects against regressions. Mark regression as PARTIAL, with the evidence, unless there is an explicit regression suite or tagging convention.

**6. Load**
- Config or scripts for k6, Locust, JMeter, Gatling, Artillery, Vegeta, wrk, hey, Tsung.
- Load test steps in CI or a documented script with target virtual user counts or requests per second.

**7. Stress**
- Load tests that ramp beyond expected capacity until failure: ramp-up stages with increasing targets, or explicit "breakpoint" or "spike" scenarios.
- Note: a load test with only one target level is LOAD, not STRESS.

**8. Security**
- Security scanners in CI: OWASP ZAP, Semgrep, CodeQL, Snyk, Trivy, Bandit, Brakeman, gosec, SonarQube security rules, Dependabot alone does not count as a security test but note it.
- Tests that send injection payloads, malformed tokens, cross-user access attempts, or XSS strings and assert rejection.
- Penetration test reports or scheduled pentest references in docs.

**9. Contract**
- Pact, Spring Cloud Contract, Schemathesis, Dredd, Prism, or OpenAPI validation tests that check responses against a spec.
- Consumer-driven contract files (`*.pact.json`, pact broker configs).
- Schema validation of responses in integration tests counts as PARTIAL.

**10. Snapshot**
- Snapshot files: `__snapshots__/`, `*.snap`, `*.approved.*`, `*.golden`, `testdata/*.golden`, ApprovalTests files, Verify (C#) files.
- Assertions like `toMatchSnapshot`, `assert_matches_snapshot`, `cupaloy`, `goldie`.

**11. Property-Based**
- Imports or usage of Hypothesis (Python), fast-check (JS/TS), QuickCheck or PropCheck (Haskell, Erlang, Elixir StreamData), jqwik (Java), FsCheck (.NET), proptest or quickcheck (Rust), testing/quick or rapid (Go).
- Tests that generate inputs and assert invariants rather than fixed examples.

**12. Mutation**
- Config or CI steps for Stryker (JS/TS/C#), mutmut or cosmic-ray (Python), PIT/pitest (Java), Mutant (Ruby), infection (PHP), Muter (Go).
- A mutation score threshold enforced in CI.
- Mutation tools installed but never run in CI or docs: mark PARTIAL.

### Step 4: Assign a status to each type

Use exactly three statuses:

- **PRESENT:** The type is used in the project, with real tests or configured runs that exercise it. Cite the test directories, file counts, and at least one representative file.
- **PARTIAL:** The type exists in some form but is narrow, unrun, or not enforced. Examples: integration tests that use only an in-memory database, a smoke test that is not run in CI, a mutation tool configured but not run, a load script with no target.
- **MISSING:** No evidence of the type anywhere in the repo.

Rules for statuses:

- Do not mark PRESENT from a config file alone. Confirm that tests exist and that something runs them, either in CI or in a documented script.
- Do not mark PRESENT when the type is only referenced in a README. Mark PARTIAL and say so.
- Check whether tests are actually run. A test suite that CI never executes is PARTIAL.
- If a type's tests live outside the repo (a separate QA repository, a vendor-hosted tool), mark UNCLEAR and name where to look.
- Do not invent file paths or counts. Confirm them before citing.

### Step 5: Add quality notes

For the types marked PRESENT or PARTIAL, add one or two notes on quality where it is visible: tests with no assertions, tests that are skipped (`skip`, `xit`, `@Disabled`, `pytest.mark.skip`) and how many, flaky-test markers, or tests that only check that code doesn't throw. Count skipped tests with a grep; these are a common hidden gap.

### Step 6: Write the report

Save as `test-coverage-report.md` in the project root, or where the user asks. Use this structure:

```
# Test Coverage Audit

**Project:** <name or path>
**Date:** <date>
**Stack detected:** <languages, frameworks, test runners>
**Scope:** <directories and CI files reviewed; anything not reviewed or outside the repo>

## Summary

| # | Test type | Status | Evidence (short) |
|---|-----------|--------|------------------|
| 1 | Unit | PRESENT / PARTIAL / MISSING / UNCLEAR | e.g. 412 tests in `tests/unit` |
... (all 12)

**Result:** X present, Y partial, Z missing, W unclear.

## Details

### 1. Unit: PRESENT
- Location: `tests/unit/` (34 files, roughly 412 test cases)
- Run by: `npm test` in `.github/workflows/ci.yml:22`
- Representative file: `tests/unit/pricing.test.ts`
- Notes: 6 tests are skipped (`grep -r "it.skip"` finds them in `tests/unit/cart.test.ts`).

... (one section per type)

## Gaps worth closing first
<3 to 5 items ranked by impact for this project, one sentence each. Choose from the missing and partial types, weighing what the project does: a public API benefits most from contract and security, a data pipeline from property-based and integration, a game server from load and stress.>

## Items needing your input
<UNCLEAR items: what would resolve each>
```

### Step 7: Summarize in chat

Reply with the summary table, the top gaps, and the path to the report. Keep it short.

## Boundaries

- **Read-only by default.** Do not write, generate, or modify tests during an audit. Offer to add tests for a gap only if the user asks.
- **Do not run the test suite** unless the user asks. Running tests can need services, credentials, or can change data. If asked, check first that the environment is safe, such as a local or test database.
- **Do not run load, stress, or security scans against live systems.** Reading their config and scripts is fine.
- **Do not judge test quality beyond visible signals.** A static audit can say a suite exists and looks substantial; it cannot say the tests are good.
- **Be honest about scope.** Note in the report which directories and CI files were checked, and which were not.
- **Scale to the project.** For a very large monorepo, ask the user which services to audit first.

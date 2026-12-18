# Testing and reliability

All numbers come from the private repository's logs and lab files, with their dates.

## The gate: one command, one verdict

`check.sh` runs static analysis, both app configurations' test suites, accessibility checks, website checks and licence checks, and ends with `RESULT: OK` or `RESULT: PROBLEMS`.

Latest full run:

| Check | Result |
|---|---|
| Static analysis | No issues |
| Tests, full build | 1,319 passed |
| Tests, family build (no email features) | 1,273 passed, 5 skipped (email-only) |
| Automated accessibility checks: 44-pt targets, labels, text at 1×, 2×, 3× | No findings |
| Website: accessibility, languages | OK |
| Rust licence notices | Up to date (246 crates) |

**What the tests verify:** chat and search behaviour, incognito rules, pairing, family threads, iPad layouts at every size, and the real connection. **What they don't judge:** that the AI's answers are good. That's measured separately.

## Answer quality and safety

- An answer-check harness runs real conversations against the home model with must-pass rules.
- A nightly run on a Windows PC tests the latest code against the family model. Longer overnight lab runs compare several models.
- A small custom MCP server lets Claude ask the real app test questions and read back compact results. It never reads family chats.
- Results are reported per model. Homlet's own code is deliberately not tuned to any single model.

## Separate AI-assisted review

12 code reviews by a second Claude model in fresh sessions, plus earlier reviews by ChatGPT. Every finding is checked against the code before anything changes, and confirmed bugs get a regression test.

## Real devices

Builds go to real iPhones through TestFlight and to two Macs. Device checks include the phone on cellular, the Mac asleep and restarted, and the app sent to the background.

## Bugs found and fixed (examples)

- The iPhone refused to load the networking library (a release-build setting; see the engineering challenges).
- A dropped connection could lose part of an answer.
- Incognito edge cases found in outside review.

Each was fixed with a test.

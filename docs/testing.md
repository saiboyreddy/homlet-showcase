# Testing and reliability

All numbers come from the private repository's logs and lab files, with their dates.

## The gate: one command, one verdict

`check.sh` runs static analysis, both app configurations' test suites, accessibility checks, website checks and licence checks, and ends with `RESULT: OK` or `RESULT: PROBLEMS`.

Last full run, 13 Dec 2026:

| Check | Result |
|---|---|
| Static analysis | No issues |
| Tests, full build | 1,319 passed |
| Tests, family build (no email features) | 1,273 passed, 5 skipped (email-only) |
| Accessibility: 44-pt targets, labels, text at 1×, 2×, 3× | No findings |
| Website: accessibility, languages | OK |
| Rust licence notices | Up to date (246 crates) |

**What the tests prove:** chat and search behaviour, incognito rules, pairing and signed requests against the real gateway, family threads, iPad layouts at every size including Slide Over and Split View, and the connection over real Iroh. **What they don't prove:** that the AI's answers are good. That's measured separately.

## Answer quality and safety

- An answer-check harness runs real conversations against the home model with must-pass rules.
- A nightly run on a Windows PC tests the latest code against the family model. Longer overnight lab runs compare several models.
- A small custom MCP server (Python standard library, JSON-RPC over stdio) lets Claude ask the real app questions and read back compact results. It's for test questions only and never reads family chats.
- Results are reported per model. Homlet's own code is deliberately not tuned to any single model.

## Independent review

12 code reviews by a second Claude model in fresh sessions, plus earlier reviews by ChatGPT. Every finding is checked against the code before anything changes, and confirmed bugs get a regression test.

## Real devices

Builds go to real iPhones through TestFlight and to two Macs. Device checks include the phone on cellular, the Mac asleep and restarted, and the app sent to the background.

## Bugs found and fixed (examples)

- iOS refused to load the Rust library (misaligned string table from `strip = true`).
- An answer cut short by a dropped connection lost the part already kept (found and fixed 18 Dec 2026).
- Incognito edge cases and search fallbacks found in outside review, each fixed with a test.

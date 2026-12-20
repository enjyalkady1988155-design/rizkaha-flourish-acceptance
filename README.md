![Rizkaha / Flourish](banner.svg)

# Rizkaha / FLOURISH — Acceptance & Isolation Pack

![Rizkaha isolation demo](docs/screenshot.svg)

Owner-isolation acceptance pack for a Firebase app: a contract model with automated tests, candidate owner-only Firestore rules, and a guarded live-acceptance script. The main app code lives elsewhere and is **not** included here — this repo proves the privacy contract the app must satisfy.

## What it does

Defines, as executable tests, the rule a multi-user app must never break: **one user can never read or write another user's data, anonymous access is denied, and a write without server credentials fails closed instead of pretending to succeed.**

## The problem

A multi-user app cannot be trusted in production until isolation is proven, not assumed. The dangerous failures are silent: a cross-user read that returns someone else's profile, or a "saved" message when nothing was actually stored server-side.

## How it works

1. **Contract model** (`acceptance/isolation_model.py`) — a small local model of the required persistence contract: owner save with durable-write acknowledgement, owner-only read/delete, cross-user and anonymous denial, and `FailClosed` (HTTP 503) when admin credentials are absent.
2. **Automated tests** (`acceptance/test_isolation_model.py`) — six tests covering save → re-auth → server read, cross-user read denial, cross-user write denial, anonymous denial, fail-closed behaviour, and cleanup.
3. **Candidate Firestore rules** (`firestore.rules.candidate`) — owner-only access to `/users/{uid}` with a field allowlist, everything else denied by default. Marked candidate-only: diff against the real schema and get owner approval before deploying.
4. **Guarded live acceptance** (`acceptance/live_acceptance.mjs`) — creates two temporary users against the real API, proves save → re-auth → read-back and cross-user isolation, then deletes everything it created. It refuses to run without explicit approval flags and environment variables, and refuses a known production project without a separate prod-approval flag.

## Quick start

The contract tests need only Python 3 (stdlib):

```bash
cd acceptance
python3 -m unittest test_isolation_model -v
```

The live script is **not** a quick start: run it only after owner approval, with `ALLOW_LIVE_ACCEPTANCE=1` and `APP_BASE_URL` / `FIREBASE_API_KEY` / `FIREBASE_PROJECT_ID` set for a non-production project first.

## Example output

```text
test_anonymous_denied ... ok
test_cleanup ... ok
test_cross_user_read_denied ... ok
test_cross_user_write_denied ... ok
test_fail_closed_without_admin ... ok
test_save_reauth_read ... ok

Ran 6 tests in 0.001s

OK
```

## Features

- Isolation contract as runnable tests, not a checklist on paper
- Fail-closed writes: no credentials → 503, nothing stored, no fake success
- Candidate owner-only Firestore rules with field allowlist and deny-by-default
- Live acceptance with hard guards (approval flags, prod refusal, temp-user cleanup)
- No secrets in the repo — credentials come from environment variables only

## Tech stack

Python 3 (stdlib) contract model and tests, Firestore security rules, Node.js live-acceptance script (fetch, no dependencies).

## Tests

6/6 passing, re-run 2026-12-20 (output above). These tests prove the *contract model*; they do not by themselves prove the live app — that is what the guarded live-acceptance script is for, and live production acceptance is still pending account access.

## Original vs ready-made

Firebase provides the primitives (Auth, Firestore rules, emulators) and its documentation shows generic owner-only patterns. What ready-made material does not give you is *this app's* acceptance contract: the exact save/re-auth/read-back flow, the fail-closed-instead-of-localStorage behaviour, and a guarded script that proves isolation against the real API and cleans up after itself. This pack is that app-specific layer, written before trusting the app with real users.

## Status

Acceptance pack complete; live production acceptance pending account access. Pre-revenue. Related Arabic-language products in the portfolio: [side-hustle-hub](https://github.com/enjyalkady1988155-design/side-hustle-hub) and [scholarship-os](https://github.com/enjyalkady1988155-design/scholarship-os).

## Privacy

This repository contains no client data, no credentials and no personal contact details. Test users and data are synthetic (`uid-a` / `uid-b`, `example.invalid` addresses).

---
Part of the portfolio of **Enjy Alkady** — AI operations & automation for small businesses (Egypt / GCC). More projects: https://github.com/enjyalkady1988155-design

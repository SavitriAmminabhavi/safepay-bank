# Test Plan: SafePay Demo Bank

**Objective:** verify login, money transfer, history and logout.

## Requirements
- Login: user "demo" (case and outer spaces ignored), password "Test@123" (case sensitive). Lock after 3 wrong tries until refresh.
- Payee: 2 to 30 letters and spaces. Account: exactly 10 digits.
- Amount: ₹1 to ₹5000 inclusive, up to 2 decimals, not above balance.
- Note: optional, up to 50 characters.
- History: newest first; search by payee ignores case.

**In scope:** functional, boundary, negative, UI, basic accessibility, browser checks.
**Out of scope:** real money, server, API, security audit, load testing.
**Environment:** Chrome and one other browser; one phone and one computer.
**Entry criteria:** app opens, 100 test cases ready.
**Exit criteria:** all cases run, failures logged, no open high-severity bugs.
**Risks:** data is not saved; few devices available.
**Deliverables:** plan, test cases, bug report, summary of results.

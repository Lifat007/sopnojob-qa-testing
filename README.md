# SopnoJob: Manual Testing (Website and Android App)

Manual black-box testing of SopnoJob, a Bangla job exam preparation platform.

**Tester:** Ariful Islam Lifat, SQA Tester  
**Test period:** 14–15 December 2026  
**Full report:** [SopnoJob Test Report v1.0 (PDF)](Test-Report/SopnoJob_Test_Report_v1.0.pdf)

## Results

| Area | Test cases | Pass | Fail |
|---|---|---|---|
| Website, before login | 21 | 15 | 6 |
| Website, after login | 44 | 26 | 18 |
| Android app | 22 | 9 | 13 |
| **Total** | **87** | **50** | **37** |

| Severity | Website | Android app | Total |
|---|---|---|---|
| Major | 4 | 3 | 7 |
| Minor | 19 | 11 | 30 |
| Trivial | 5 | 4 | 9 |
| **Total** | **28** | **18** | **46** |

## Scope

- **Website:** login, registration, forgot password/OTP, search, MCQ practice, model tests, videos, profile, exam reminder, premium page, logout
- **Android app:** the same flows, plus Google sign-in, Back button, rotation, offline mode, background/resume, notifications, dark mode and app–web sync
- **Not covered:** real payments, account deletion, full password reset with a real OTP, load and penetration testing

## Test types

Functional, negative/validation, boundary, UI/usability and basic security checks.

## Environment

- Website: Chromium-based desktop browser, 1024×768, and mobile emulation at 375×812
- Android: Xiaomi phone (MIUI), app installed from Google Play

## What the report contains

- Executive summary and the major bugs in fix order
- Test cases with steps, expected and actual results
- Bug reports with severity, priority and steps to reproduce
- Fix recommendations and next steps

## Note on this public copy

Details of two issues (BUG-26 and BUG-47) are withheld until they are fixed. They are still included in the totals above.

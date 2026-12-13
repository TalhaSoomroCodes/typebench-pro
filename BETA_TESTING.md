# Beta Testing Checklist

Build: v0.1.0-beta.1 | File: TypeBench_Pro.exe

Suggested session: 15-25 minutes.

## Test environment

- Windows version/build:
- Keyboard layout:
- Screen resolution/display scaling:
- App version:
- Test date:

Mark each item as Pass, Fail or N/A. N/A means unavailable in your build.

## Launch and reliability

- [ ] Download and verify the executable hash.
- [ ] Launch without crashes or unexpected warnings.
- [ ] Close and reopen the application.
- [ ] Test offline after downloading, where practical.

## Typing and measurement

- [ ] Complete a 60-second test, if available.
- [ ] Test correct characters, errors, spaces and backspace.
- [ ] Confirm timer starts and stops as expected.
- [ ] Check that WPM and accuracy respond to typing and mistakes.
- [ ] Restart a test and confirm previous results do not leak into it.
- [ ] Try different passages, including legal text if available.

## Features and user experience

- [ ] Try lessons, drills and games if available.
- [ ] Try coaching and weak-key exercises if available.
- [ ] Test custom text, settings, themes and font sizes if available.
- [ ] Check readability at different display sizes.
- [ ] Check keyboard navigation and focus visibility.
- [ ] Verify history persistence and export if available.
- [ ] Note anything confusing or frustrating.

## Feedback

- Ease of use (1-5):
- Most useful feature:
- Biggest problem:
- One requested improvement:
- Would you use it again? Why?

Submit results using the Beta Feedback template. Report each distinct bug separately, with reproduction steps and redacted screenshots if useful.

## Proposed next-release criteria (maintainer only)

- [ ] At least 10 independent tester submissions.
- [ ] Core tests pass on Windows 10 and 11 (64-bit).
- [ ] No known unresolved P0 or P1 issues.
- [ ] WPM and accuracy calculations checked against expected values.
- [ ] Download, hash and release notes verified for the new build.

# Agent Rules — Oasis Bass Coach

These rules apply to every coding agent and every implementation slice in this repository.

## 1. Non-negotiable development loop

Work in small, reviewable increments:

1. Read `README.md`, the master specification, the relevant slice brief, architecture notes and shared contracts before changing code.
2. Inspect the current repository state and run the existing baseline checks.
3. Implement the smallest useful vertical increment.
4. Run targeted tests.
5. Run the application and perform a smoke test of the actual user flow affected by the change.
6. Run the full required verification suite for the slice.
7. Inspect the diff, remove debugging artefacts and update documentation.
8. Commit the verified increment to the project repository.
9. Report exactly what was tested, the commands used, results, commit SHA and any limitations.

Do not accumulate a large untested change set. Smoke-test continuously while building, not only at the end of a slice.

## 2. Smoke testing is mandatory during implementation

A smoke test is required:
- After initial project setup.
- After every meaningful user-visible feature increment.
- After changes to routing, state, persistence, audio capture, audio processing or shared contracts.
- Before every commit that claims a feature is working.
- At the end of every implementation slice.

Smoke tests must exercise the running application, not just compile-time checks.

Examples:
- Launch the app and load the affected route.
- Navigate through the relevant user journey.
- Verify controls respond and expected state changes appear.
- Refresh and confirm persisted state where applicable.
- Check browser console and application logs for errors.
- For audio features, test both tuner mode and practice note-event mode with the actual bass/interface. Synthetic signals are additional tests, not a substitute for real hardware validation.
- For responsive work, inspect at least the target Mac viewport and an iPad-sized viewport.

For audio capture, pitch estimation, onset detection and note-event matching, record test conditions: device, interface, instrument, browser, OS, sample rate where available, string/note/sequence, test duration, detected events, confidence, timing error, calibration state and observed failures. Explicitly test low E1 (~41.20 Hz), representative fretted notes and repeated same-pitch attacks.

If hardware is not available, mark the hardware smoke test BLOCKED or NOT RUN. Synthetic fixtures may validate deterministic logic but never represent real-bass accuracy or latency as passed.

## 3. Superpowers verification before completion

Before claiming any task or slice is complete, agents MUST invoke and follow the Superpowers `verification-before-completion` skill. Do not treat this as optional. If the skill is unavailable in the agent environment, report that explicitly, perform the manual verification checklist below, and mark the Superpowers verification requirement BLOCKED rather than claiming full completion. The project owner must resolve the missing skill before the slice can be marked COMPLETE.

Regardless of skill availability, the minimum required verification is:

- Run the exact relevant test command(s) after the final code change.
- Run lint and type checking where configured.
- Run the production build.
- Run the application and smoke-test the affected flow.
- Inspect the final diff and check for unintended changes.
- Confirm the command output and exit status; do not rely on remembered or earlier test results.

A test run performed before the final edit does not verify the final code. If any code changes after verification, rerun the affected checks.

Never say "verified", "passing", "complete" or equivalent unless the corresponding checks were actually executed and passed. Clearly distinguish PASS, FAIL, BLOCKED and NOT RUN. Do not fabricate screenshots, logs, test results or hardware evidence.

## 4. Commit policy

The canonical repository is:

https://github.com/bernardhanna/Oasis-Bass-Coach

Commit regularly as verified increments are completed. Do not wait until an entire phase or feature is finished.

Commit rules:
- Commit only after the relevant tests and smoke test have passed.
- Keep commits small, focused and logically coherent.
- Use imperative, descriptive commit messages, e.g. `Add audio input device selector`.
- Do not commit broken or knowingly unverified work as complete.
- Do not amend, rewrite or force-push shared history unless explicitly authorised.
- Do not commit secrets, API keys, credentials, personal recordings or imported commercial song audio/tab material. Personal-use imported content must remain local and be excluded from the public source repository by default.
- Keep generated files and local environment files out of commits unless explicitly required.
- Before committing, inspect `git status` and `git diff`.
- After committing, confirm the commit exists on the intended branch and report its SHA.
- If working in parallel, use separate branches/worktrees and integrate through reviewed changes. Do not have agents concurrently edit or commit the same files.

If a change is incomplete but worth preserving, either keep it uncommitted on its task branch or make an explicitly labelled work-in-progress commit only when the project owner approves. Never present it as a completed slice.

## 5. Slice completion gate

A slice may be marked COMPLETE only when all applicable items are satisfied:

- [ ] Acceptance criteria demonstrated.
- [ ] Relevant automated tests pass.
- [ ] Type checking and lint pass.
- [ ] Production build passes.
- [ ] Running application smoke test passes.
- [ ] Relevant responsive checks pass.
- [ ] Real-hardware test passes where required, or is explicitly marked BLOCKED.
- [ ] No unexplained console errors or warnings introduced.
- [ ] Final diff reviewed.
- [ ] Documentation updated.
- [ ] Verified changes committed to the repository.
- [ ] Completion report includes evidence and commit SHA.

A slice with an unmet mandatory item is not complete. Report its actual status.

## 6. Completion report format

Every agent must finish with:

- **Status:** COMPLETE / PARTIAL / BLOCKED
- **Slice:** identifier and title
- **Implemented:** concise list
- **Files changed:** paths
- **Verification:** exact commands and PASS/FAIL results
- **Smoke test:** flow exercised and observed result
- **Hardware checks:** device and notes, or NOT RUN/BLOCKED
- **Known issues:** explicit list
- **Commit:** branch, message and SHA
- **Next dependency:** what can safely proceed

## 7. Scope and collaboration

- Implement only the assigned slice and its necessary supporting changes.
- Read existing code before modifying it.
- Preserve established interfaces and shared contracts.
- Do not silently change architecture or shared types.
- Avoid unrelated refactoring and unnecessary dependencies.
- Do not create placeholder behaviour and report it as functional.
- Do not invent audio measurements or AI conclusions.
- Keep core learning, tuner and exercise functionality independent of Open Notebook and external AI availability. Visual/theory exercises must remain usable without audio hardware; audio-required exercises must show a clear unavailable state and offer a visual alternative where possible.
- If a requirement is ambiguous or conflicts with the master specification, stop and report the conflict rather than guessing.

## 8. Definition of done

The objective is a reliable, testable beginner bass-learning product that takes the learner from setup and fundamentals through to a complete beginner-adapted first Oasis song. A green build alone is not proof that the learner-facing feature works.
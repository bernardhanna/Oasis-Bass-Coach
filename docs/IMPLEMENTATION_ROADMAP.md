# Implementation Roadmap — Oasis Bass Coach Phase 1

This roadmap is the delivery order for the master specification. Every slice is independently testable and must follow [AGENT_RULES.md](../AGENT_RULES.md).

## Delivery principles

- Build the smallest working vertical increment.
- Smoke-test continuously as each increment is implemented.
- Use Cursor with the installed Superpowers workflows. Before claiming completion, agents must use Superpowers verification-before-completion and provide the evidence.
- Commit small verified increments regularly to the canonical GitHub repository.
- Do not start dependent slices until their contracts and prerequisites are stable.
- Keep audio processing local and deterministic.
- Hardware checks that cannot yet be performed must be reported BLOCKED/NOT RUN, never passed.

## Phase 1 slice order

The curriculum and learner journey are mastery-based, not day-based. Do not implement a 30-day countdown, daily unlock schedule or overdue status. Skill modules advance when their prerequisites and mastery gates are satisfied.

| ID | Slice | Depends on | Exit result |
|---|---|---|---|
| 00 | Repository and app foundation | None | App boots, test/build/lint pipeline works |
| 01 | Application shell | 00 | Navigation, responsive shell, route smoke tests |
| 02 | Tuner audio input and diagnostics | 00–01 | User can select interface input, grant permission and see live signal |
| 03 | Tuner pitch-estimation proof | 02 | Reliable open-string frequency estimates, especially E1, validated with a real bass |
| 04 | Built-in chromatic tuner | 03 | Usable E-A-D-G tuner with cents deviation and clear in-tune state |
| 05 | Fretboard model and visualisation | 00 | Correct note mapping and interactive visual |
| 06 | Curriculum and progress model | 00 | Data-driven programme and persisted progression |
| 07 | Lesson experience | 01, 06 | Lessons render and completion persists |
| 08 | Exercise engine v1 | 05–06 | Visual/fretboard-led note and rhythm exercises work without audio recognition |
| 09 | Metronome and rhythm feedback | 08 | Tempo and metronome practice works |
| 10 | Learning assessment and session reports | 08–09 | Quiz, completion and metronome outcomes are transparently reported |
| 11 | AI tutor foundation | 06, 10 | Contextual tutor uses actual learner state and metrics |
| 12 | Open Notebook adapter | 11 | Optional source-grounded knowledge integration |
| 13 | Live Forever song module | 08–10 | Section practice and complete beginner arrangement |
| 14 | Integration, hardware and release verification | 00–13 | End-to-end Phase 1 acceptance passed |

## Recommended parallelism

Initially:
- Agent A: Slice 00, then 01.
- Agent B: research and prototype Slice 02/03 only after agreeing audio contracts with Agent A.
- Agent C: Slice 05 as an isolated component, following shared types.
- Do not run agents concurrently against the same files or shared contracts.

After the foundation and contracts are stable, parallelise independent content and UI work using separate branches/worktrees. Integrate and verify before downstream work.

## Technical gates

### Gate A — Application foundation
Must boot locally, run automated tests, lint, typecheck and build. A browser smoke test must open the app and navigate its initial route.

### Gate B — Tuner audio feasibility
Must enumerate/select the audio interface, receive real bass input and estimate the four open-string fundamentals E1/A1/D2/G2 accurately enough for tuning. Record sample rate, browser, device, confidence and observed errors. Synthetic test tones are supplemental only.

This gate validates the tuner only. It does not authorise audio-based exercise scoring.

### Gate C — Curriculum and exercise integration
A learner can open a lesson, launch a visual/metronome-led exercise, complete it, see measured learning feedback and retain the result after refresh.

### Gate D — First-song learning
A learner can practise each section, join sections and perform the complete permitted beginner arrangement with a final report.

### Gate E — Release
Run the full automated suite, production build, Mac browser smoke test, iPad viewport/compatibility checks and available hardware tests. Document anything blocked.

## Phase 1 does not include

General audio note recognition and performance scoring, PickHero-style scrolling tab follow, automatic transcription, source separation, Guitar Pro parsing, advanced wait mode, or a full commercial song catalogue. These belong to later phases and must not delay the first song.

## Commit strategy

Commit after each verified increment, not merely after each whole slice. Use focused imperative messages, for example:
- `Scaffold React TypeScript application`
- `Add responsive application navigation`
- `Add audio input device diagnostics`
- `Implement bass pitch estimation`
- `Add chromatic bass tuner`

Every completion report must include the commit SHA and exact verification evidence.

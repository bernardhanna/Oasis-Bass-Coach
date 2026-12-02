# Implementation Roadmap — Oasis Bass Coach Phase 1

This roadmap is the delivery order for the master specification. Every slice is independently testable and must follow [AGENT_RULES.md](../AGENT_RULES.md).

## Delivery principles

- Build the smallest working vertical increment.
- Smoke-test continuously as each increment is implemented.
- Use Cursor with the installed Superpowers workflows. Before claiming completion, agents must use Superpowers verification-before-completion and provide the evidence.
- Commit small verified increments regularly to the canonical GitHub repository.
- Do not start dependent slices until their contracts and prerequisites are stable.
- Keep audio processing local and deterministic. Tuner and practice recognition share capture and pitch-estimation foundations.
- Hardware checks that cannot yet be performed must be reported BLOCKED/NOT RUN, never passed.
- Do not block theory, visual learning or the application shell on audio hardware availability.

## Phase 1 slice order

The curriculum and learner journey are mastery-based, not day-based. Do not implement a 30-day countdown, daily unlock schedule or overdue status. Skill modules advance when their prerequisites and mastery gates are satisfied.

| ID | Slice | Depends on | Exit result |
|---|---|---|---|
| 00 | Repository and app foundation | None | App boots; test/build/lint/typecheck pipeline works |
| 01 | Application shell | 00 | Responsive navigation, route smoke tests and base design system |
| 02 | Shared audio capture and diagnostics | 00–01 | Input selection, permissions, signal meter, device errors and local capture lifecycle |
| 03 | Bass pitch/onset feasibility proof | 02 | Confidence-qualified pitch frames and candidate note events; synthetic tests plus real-bass validation plan/results |
| 04 | Built-in chromatic tuner | 03 | Usable E-A-D-G tuner with frequency, cents, stability and clear in-tune state |
| 05 | Practice note-event matcher | 03 | Target sequence matcher classifies correct/incorrect/missed/uncertain events in deterministic tests |
| 06 | Fretboard model and visualisation | 00 | Correct note mapping and interactive visual |
| 07 | Curriculum and progress model | 00 | Data-driven programme, evidence categories and persisted progression |
| 08 | Lesson experience | 01, 07 | Lessons render and completion persists |
| 09 | Exercise engine v1 | 05–08 | Visual/fretboard and audio-assisted single-note exercises run; clear input-unavailable fallback |
| 10 | Metronome and rhythm feedback | 09 | Tempo, count-in and rhythm practice work; tap metrics calibrated before blocking progression |
| 11 | Assessment, gates and session reports | 07, 09–10 | Quiz, audio note, calibrated timing and self-check evidence reported separately |
| 12 | AI tutor foundation | 07, 11 | Contextual tutor explains actual evidence without inventing or changing results |
| 13 | Open Notebook adapter | 12 | Optional source-grounded knowledge integration |
| 14 | Live Forever song module | 05, 09–11 | Personal-use arrangement import/content, section practice, audio note feedback and guided full run-through |
| 15 | Integration, hardware and release verification | 00–14 | End-to-end Phase 1 acceptance passed |

### Audio sequencing and calibration

- Slice 03 proves the shared audio foundation. Do not create two unrelated capture/pitch implementations for tuner and practice.
- Slice 04 may proceed once pitch estimation is sufficiently stable for tuning; it does not wait for the full exercise matcher.
- Slice 05 establishes onset segmentation and deterministic target matching before the exercise UI depends on it.
- Note accuracy can be reported when confidence-qualified events are available.
- Onset timing feedback must be labelled unavailable until the relevant browser/device latency calibration passes.
- Note-duration grading, muting analysis, physical technique recognition, polyphony and transcription are not Phase 1 acceptance requirements.
- If the real bass/interface is not yet available, synthetic and recorded test fixtures can support development, but the hardware validation remains BLOCKED/NOT RUN.

## Recommended parallelism

Initially:
- **Agent A — Foundation:** Slice 00, then Slice 01. Owns project structure, scripts, test/lint/typecheck/build and responsive shell.
- **Agent B — Audio research/prototype:** Inspect the audio engine spec and shared contracts. Begin only after Slice 00 establishes the project and after agreeing shared interfaces with Agent A. Work on Slice 02/03 in an isolated branch/worktree.
- **Agent C — Learning content:** Create detailed Module A lesson content against the curriculum and Bass Teaching Quality Standard. Keep work in content/docs files and do not alter shared runtime contracts.

Slice 06 fretboard can be started as a separate isolated workstream once the domain contract is agreed. Do not have agents concurrently edit the same files or shared contracts. Integrate and verify before downstream work.

## Technical gates

### Gate A — Application foundation
Must boot locally, run automated tests, lint, typecheck and build. A browser smoke test must open the app and navigate its initial route.

### Gate B — Shared audio feasibility
Must enumerate/select the interface, receive real bass input, estimate fundamentals and detect note attacks. Record sample rate, browser, device, confidence, event segmentation, onset latency and observed errors. Synthetic test signals are supplemental only. Explicitly test open E1 and representative fretted notes.

### Gate C — Tuner
All four open strings E1/A1/D2/G2 must be reliably detected against a trusted reference. Unstable/low-confidence signal must not produce a false in-tune state.

### Gate D — Practice matcher
Controlled tests must prove one-to-one target/event matching, repeated same-pitch attacks, wrong pitches, missed targets, uncertain events, extra/unmatched events and low-confidence handling. Do not enable timing scoring until calibration passes.

### Gate E — Curriculum and exercise integration
A learner can open a lesson, launch a visual or audio-assisted exercise, receive only evidence-backed feedback, complete it, and retain the result after refresh. Audio absence must not break visual/theory learning.

### Gate F — First-song learning
A locally available personal-use arrangement can be practised section by section, joined into a complete sequence and played through with audio-derived pitch feedback and calibrated timing feedback where available. Imported media/tab files remain local and are not committed to the public source repository.

### Gate G — Release
Run the full automated suite, production build, Mac browser smoke test, iPad viewport/Safari compatibility checks and available hardware tests. Document anything blocked.

## Phase 1 does not include

Polyphonic/chord recognition, exact string/fret/finger verification, note-duration grading, physical technique or posture assessment, reliable muting-quality scoring, advanced PickHero-style scrolling tab follow, automatic transcription, source separation, full Guitar Pro parsing or a commercial song catalogue.

## Commit strategy

Commit after each verified increment, not merely after each whole slice. Use focused imperative messages, for example:
- `Scaffold React TypeScript application`
- `Add responsive application navigation`
- `Add shared audio input diagnostics`
- `Implement bass pitch and onset detection`
- `Add chromatic bass tuner`
- `Match detected bass notes to exercise targets`

Every completion report must include the commit SHA and exact verification evidence.

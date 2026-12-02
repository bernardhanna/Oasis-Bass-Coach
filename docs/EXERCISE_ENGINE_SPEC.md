# Exercise Engine and Mastery Rules

**Status:** Proposed implementation baseline  
**Scope:** Phase 1  
**Parent:** [Master Specification](./MASTER_SPEC.md)  
**Visual behaviour:** [Visual Learning Specification](./VISUAL_LEARNING_SPEC.md)  
**Curriculum:** [Mastery-Based Curriculum](./CURRICULUM.md)  
**Data contracts:** [Data Contracts](./DATA_CONTRACTS.md)

## 1. Purpose and non-negotiable boundary

The exercise engine delivers repeatable, structured practice and records evidence. It must distinguish what the application can measure from what the learner reports.

Phase 1 can measure:
- Virtual fretboard selections and note-identification answers.
- Quiz answers and completion.
- Exercise steps completed in the interface.
- Metronome configuration and, where implemented, learner tap timestamps.
- Tuner pitch estimates for tuning.
- Confidence-qualified bass note events during audio-required exercises.
- Target-pitch matches, missed/incorrect/uncertain notes and, after calibration, note-onset timing.

Phase 1 cannot reliably measure whether a learner:
- Used the intended physical string/fret when the same pitch exists elsewhere.
- Used the correct fretting or plucking finger.
- Muted unused strings correctly.
- Maintained good posture or hand position.
- Produced physically efficient or safe technique.
- Held a note for its exact intended duration (duration grading is deferred).

Do not treat continuous tuner pitch frames as exercise note events. Practice mode must use onset/event segmentation and confidence-aware matching. Do not infer physical technique from a learner clicking "done".

## 2. Exercise types in Phase 1

Each exercise declares a type and the evidence it can collect.

| Type | Interaction | Observable evidence |
|---|---|---|
| Knowledge check | Select, match, order or recall | Answer correctness and attempt |
| Fretboard identification | Select string/fret or note | Exact virtual selection |
| Note-location retrieval | Find a note with optional hints | Selection, hint use, response |
| Guided physical technique | Read/view instruction and practise on bass | Completion and self-check only |
| Plucking/fretting routine | Follow a prescribed repetition pattern | Completion and self-reported result |
| Rhythm recognition | Identify written/listened rhythm | Answer correctness |
| Metronome tap task | Tap along with beat | Tap timestamps and derived tap deviation if implemented |
| Visual sequence practice | Follow displayed note/string/fret sequence | Step progression, not physical playing |
| Audio-assisted note sequence | Play one bass note at a time against target events | Pitch match, missed/incorrect/uncertain events and calibrated onset timing |
| Song-section practice | Practise a local/user-provided phrase with visual, metronome and audio support | Section completion plus measured note/onset results where available |

Audio-assisted single-note and phrase exercises are included in Phase 1. They use the shared audio engine defined in [AUDIO_ENGINE_SPEC.md](./AUDIO_ENGINE_SPEC.md). The tuner remains an independent user mode, while sharing capture and pitch-estimation infrastructure.

## 3. Exercise definition

Exercise content must be data-driven and serialisable. At minimum, an exercise definition includes:
- Stable ID and schema version.
- Title, summary and module/skill links.
- Exercise type and difficulty.
- Prerequisite IDs.
- Learning objective.
- Learner instructions and terminology.
- Target sequence or question data.
- Optional visual/fretboard configuration.
- Optional tempo, count-in and subdivision settings.
- Observable evidence type.
- Completion rule and mastery criteria where applicable.
- Common errors and corrective feedback.
- Hint sequence.
- Estimated duration as guidance only.
- Content source and review status.

Keep curriculum content separate from UI components. UI components render exercise definitions; they must not contain lesson-specific answer logic.

## 4. Exercise lifecycle

1. **Prepare:** explain objective, setup, success criteria and what will be measured.
2. **Demonstrate:** show or describe the action; allow replay.
3. **Attempt:** learner performs the task or makes an answer/selection.
4. **Feedback:** provide immediate, specific feedback based on available evidence.
5. **Retry:** allow another attempt, optionally with a hint or slower tempo.
6. **Reflect:** record self-assessment separately from measured results.
7. **Complete:** save outcome and suggest the next useful activity.

The learner may pause, leave and resume. Repeating an exercise must not erase prior attempt history.

## 5. Feedback model

Feedback must be:
- Specific to the observed response.
- Immediate where a deterministic response exists.
- Honest about evidence and uncertainty.
- Actionable: explain what to change or review.
- Calm and respectful; never humiliating or patronising.

For a wrong fretboard selection, state the correct string/fret/note and explain the relationship. For an audio-assisted exercise, report only detected pitch and calibrated onset evidence. Do not claim exact string/fret fingering or physical technique. For physical technique without relevant sensors, ask the learner to check a concrete criterion and record it as self-reported.

Feedback categories:
- Correct answer / selection.
- Incorrect answer / selection.
- Hint used.
- Incomplete / abandoned.
- Self-reported completed.
- Measured tap outcome (only if actual tap timestamps were captured).
- Unavailable / uncertain evidence.

Never convert missing evidence into a pass or fail.

## 6. Mastery and progression

### 6.1 Skill states

A skill may be:
- not-started
- in-progress
- developing
- mastered
- needs-review

A skill's status is derived from its configured evidence and gate rules, not from time spent or number of sessions alone.

### 6.2 Gate configuration

Each progression gate specifies:
- Stable gate ID.
- Required skill IDs and prerequisites.
- Required exercise IDs.
- Evidence types allowed.
- Explicit pass thresholds.
- Minimum qualifying attempts (normally two).
- Whether attempts must be separate sessions or simply separate attempts; default is separate attempts for high-value retention gates only when this is pedagogically justified.
- Retention/review rule if applicable.
- Failure feedback and revision recommendations.

A qualifying attempt must satisfy every required criterion. A single high score must not conceal a failed critical criterion. Avoid arbitrary percentages unless the task has a defensible number of items and a defined threshold.

### 6.3 Repeatability and retention

- For basic factual checks, require a clear correct answer and use spaced retrieval later.
- For note-location tasks, require correct selections across a configured set and repeat success on a later attempt.
- For metronome tap tasks, thresholds must be validated and shown transparently; do not use tap metrics as a proxy for bass timing.
- For physical technique tasks, mastery is provisional/self-reported in Phase 1. The UI must label this evidence and must not imply sensor verification.
- Gate criteria and attempt outcomes must be visible to the learner.
- Repeated failure should trigger a smaller prerequisite exercise or a clearer demonstration, not simply more of the same test.

### 6.4 Access and retries

- A failed gate does not block access to practice, review, tuner or earlier lessons.
- Only lessons with genuine prerequisite dependencies may remain progression-locked.
- Always offer a useful next action.
- Do not use streaks, deadlines, countdowns or calendar time.
- Allow learners to revisit mastered material.

## 7. Recommendation logic

The first recommendation engine should be deterministic and explainable. Do not ask an LLM to calculate mastery.

Priority order:
1. Required prerequisite skill that is not yet secure.
2. A failed gate criterion with a specific revision activity.
3. A skill marked needs-review based on recent evidence or configured review interval.
4. The next available curriculum lesson.
5. An optional challenge when all immediate prerequisites are secure.

Recommendation output should include:
- Recommended lesson/exercise ID.
- Reason in plain language.
- Skill it supports.
- Whether it is required, review or optional.
- Evidence that triggered the recommendation.

Do not infer that a learner is struggling solely because they took a long break.

## 8. Attempt records and reporting

Store, where relevant:
- Exercise ID and version.
- Start/completion timestamps.
- Attempt number.
- Answers/selections.
- Hint usage.
- Configured target and criteria.
- Actual measured values and their units.
- Self-reported checklist responses.
- Outcome and reason.
- App version/schema version.

Reports must separate:
- **Measured:** derived from app-observed interaction or tap timestamps.
- **Knowledge:** quiz/recall correctness.
- **Self-reported:** learner says they completed or felt confident.
- **Audio-measured:** confidence-qualified pitch events, target coverage, note accuracy and calibrated onset timing.
- **Not assessed:** physical playing quality, exact fingering/string choice where pitch is ambiguous, muting and note-duration quality not observable/reliably measurable in Phase 1.

Do not produce one opaque overall performance score. A clearly labelled note-accuracy percentage is allowed when based on confidence-qualified matched note events with its denominator explained. Timing is a separate metric and is unavailable until calibrated. Session summaries must state what was measured and what was not.

## 9. Data integrity and deterministic logic

- Exercise outcomes and gate decisions must be computed in application logic from validated inputs.
- The AI tutor may explain the result but must not change it.
- Store raw evidence or a sufficient reproducible summary for audit/debugging.
- Version criteria so changing a gate does not silently rewrite old attempts.
- Treat missing, invalid or low-confidence measurements as unavailable.
- Use stable IDs and schema migrations.
- Do not allow client-supplied AI text to mark a skill mastered.

## 10. Phase 1 acceptance tests

1. Every exercise type declares its evidence type.
2. A wrong virtual fretboard selection is marked incorrect with a useful correction.
3. A correct virtual selection can be recorded without implying the learner physically played it.
4. A hint-assisted answer is distinguishable from unaided retrieval.
5. A physical technique task records only completion/self-report.
6. An audio note exercise can match detected pitch events to targets in controlled synthetic-signal tests and real-bass pilot tests.
7. Low-confidence events are uncertain, not incorrect; missed notes are assigned only after a defined matching window.
8. Timing results are unavailable until device/browser latency calibration passes.
9. A tap task reports tap timing only when actual timestamps exist.
10. Gate status is deterministic and traceable to attempt records.
11. A gate normally requires repeatable qualifying attempts.
12. Failed gates recommend a targeted revision activity.
13. Repeated attempts preserve history and do not penalise the learner.
14. AI output cannot change exercise results, attempt evidence or mastery state.
15. Missing or uncertain evidence never becomes a pass.
16. Recommendations explain why they were selected.

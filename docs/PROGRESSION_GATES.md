# Progression Gates — Phase 1

**Status:** Proposed implementation baseline; numerical thresholds marked provisional require validation.
**Parent:** [Curriculum](./CURRICULUM.md)
**Lessons:** [Lesson Catalogue](./LESSON_CATALOG.md)
**Exercise rules:** [Exercise Engine](./EXERCISE_ENGINE_SPEC.md)
**Tutor behaviour:** [AI Tutor](./AI_TUTOR_SPEC.md)

## 1. Three separate kinds of progress

Phase 1 can measure confidence-qualified pitch events during audio exercises and calibrated onset timing where supported. Keep these evidence tracks separate:

1. **App-verified knowledge:** quiz answers, virtual fretboard selections and ordering tasks.
2. **Tuner verified:** stable pitch measurements used for tuning.
3. **Audio-measured practice:** detected note events matched to exercise targets; onset timing only when calibrated.
4. **Learner self-checked:** physical posture, plucking/fretting mechanics, coordination, muting and other technique reflections.
5. **Guided completion:** learner has followed the complete visual/audio-guided practice sequence.

The application may report that a target pitch was detected and matched when audio evidence supports that result. It must not translate note matching into a claim that the learner used the intended fingering, played with correct physical technique or achieved a fully correct performance.

Learner-facing evidence labels:
- **Verified knowledge:** the app checked the answer.
- **Tuner verified:** stable pitch readings met tuner criteria.
- **Audio-measured notes:** the engine detected and matched pitch events; it does not prove exact string/fret fingering or technique.
- **Timing measured:** onset timing was assessed only after calibration passed.
- **Self-checked practice:** learner completed a physical checklist; the app did not observe technique.
- **Guided sequence completed:** learner completed the guided sequence; only explicitly displayed audio metrics were assessed.

## 2. Attempt and retry policy

- Objective knowledge and fretboard gates normally require two qualifying rounds, with questions shuffled on the second round.
- Every critical criterion must pass; a high total cannot hide a wrong string order or critical note-mapping error.
- Hint-assisted responses are recorded as assisted and do not count as unaided retrieval.
- The learner may retry immediately or return later. No penalties, lives, deadlines or streaks.
- Failed attempts recommend the smallest relevant revision activity.
- Physical self-checks are never sensor-verified evidence.
- The tutor explains results but cannot change them.

## 3. Gate catalogue

### G-A1 — Instrument and string knowledge
**Lessons:** A01 | **Prerequisites:** None | **Evidence:** App-verified label/order tasks.

Pass when:
- All four strings are correctly ordered from lowest/thickest to highest/thinnest: E, A, D, G.
- At least 7 of 8 instrument-part identification items are correct in each of two shuffled rounds.
- String-order questions are correct in both rounds.

Failure action: revisit the instrument diagram and repeat a shorter label-and-identify exercise.

### G-A2 — Tuning and setup readiness
**Lessons:** A02–A03 | **Prerequisites:** G-A1 | **Evidence:** Tuner measurements plus learner setup self-check.

Pass when:
- Each open string E1, A1, D2 and G2 produces a stable, high-confidence tuner reading within a provisional ±5 cents target on two complete passes.
- Learner correctly identifies the tuning machine for each string.
- Learner completes connection and comfortable-instrument-position checklists.

The tuner criterion must be validated with a real bass and interface, especially low E1. If hardware is unavailable, mark the gate **blocked by hardware**, not passed. Posture/setup is self-checked, not app-verified.

Failure action: show the specific string/input issue and tuner diagnostics. Do not advise turning a peg when signal confidence is poor.

### G-A3 — First-note physical foundations
**Lessons:** A04–A05 | **Prerequisites:** G-A2 | **Evidence:** Audio-measured pitch sequence plus learner self-check and app knowledge check.

Pass when:
- Learner completes open-string pluck-and-stop practice for all four strings.
- In an audio-required exercise, the engine detects the expected open-string and first-fretted-note pitches with confidence-qualified results. Across two qualifying attempts, require at least 80% note accuracy and 80% target coverage (provisional; validate with real hardware before enforcing). This verifies pitch events only, not string/fret choice where pitch is ambiguous.
- Learner completes the first-fretted-note checklist at a comfortable pace.
- Learner correctly answers at least 4 of 5 questions on string/fret placement and buzzing causes.
- The knowledge check is repeated successfully once with shuffled questions.

Physical tasks are recorded as self-checked, not verified.

Failure action: replay A04/A05 demonstrations and offer a smaller two-note task. If the learner reports pain, numbness or persistent strain, stop the exercise; do not encourage repetition through pain.

### G-B1 — Plucking and fretting coordination
**Lessons:** B01–B04 | **Prerequisites:** G-A3 | **Evidence:** Audio-measured note sequence, knowledge checks and learner self-checks.

Pass when:
- Learner correctly orders index-middle alternation and passes at least 7 of 8 coordination/string-crossing questions in each of two rounds.
- Learner completes an audio-assisted target-note sequence with at least 80% note accuracy and 80% target coverage in each of two qualifying attempts (provisional; validate with real hardware). Calibrated onset timing may be shown separately when available.
- Learner completes physical practice checklists for alternation, two-hand coordination and adjacent-string crossing. Audio results do not prove which fingers or strings were used.
- Learner selects a comfortable tempo rather than being forced to meet a speed target.

Physical coordination and finger alternation remain self-checked. Audio note pitches are measured; onset timing is shown only when calibrated. No dexterity score is produced.

Failure action: isolate one movement at a time: one finger, one string, then alternation; or one adjacent-string change before a longer sequence.

### G-B2 — Muting concepts and self-check
**Lessons:** B05 | **Prerequisites:** G-B1 | **Evidence:** Concept check plus learner self-check.

Pass when:
- At least 4 of 5 muting concept questions are correct in each of two rounds.
- Learner completes the open-note stop and two-string muting self-check.
- Learner recognises that muting may involve both hands and changes with musical context.

The app does not verify that unwanted strings are actually silent.

Failure action: replay the demonstration and practise stopping one open string before adding a second string.

### G-C1 — Pulse and metronome fundamentals
**Lessons:** C01–C02 | **Prerequisites:** G-A1 | **Evidence:** Pulse/BPM knowledge and measured tapping. A bass is not required for counting or tapping exercises.

Pass when:
- At least 4 of 5 pulse/metronome questions are correct in each of two rounds.
- Learner completes two tap tasks of at least 10 beats each at a learner-selected comfortable tempo.
- Provisional tap criterion: at least 8 of 10 taps fall within ±120 ms of the intended beat in each attempt.

**Validation dependency:** ±120 ms is an initial product threshold, not a universal standard. Test timing capture and audio/visual latency on Mac and iPad before using it to unlock progression. If latency is uncalibrated or capture unreliable, collect tap data for feedback but do not make it a blocking gate. This measures tapping only, not bass playing.

Failure action: reduce tempo, count aloud and tap without the bass, then repeat the short task.

### G-C2 — Basic rhythm reading
**Lessons:** C03–C04 | **Prerequisites:** G-C1 | **Evidence:** Rhythm classification and beat-grid tasks.

Pass when:
- Learner identifies quarter notes, eighth-note pairs and rests.
- At least 8 of 10 rhythm classification items are correct in each of two shuffled rounds.
- Learner completes a visual beat-grid task containing subdivisions and rests.

Tap results are separate. This verifies rhythm understanding, not physical bass execution.

Failure action: return to one beat, add the "and" subdivision, then introduce rests.

### G-D1 — Fretboard orientation and E/A note locations
**Lessons:** D01–D03 | **Prerequisites:** G-A1 | **Evidence:** Virtual fretboard selection. These are app-based theory/retrieval skills and can be learned before the learner owns a bass.

Pass when:
- Learner answers at least 9 of 10 mixed E/A-string note-location questions correctly in each of two shuffled rounds.
- Questions include open strings, semitone movement and natural-note locations.
- At least one round requires retrieval without visible note labels or hints.

Failure action: use a guided note sequence, then repeat with fewer notes before returning to the mixed set.

### G-D2 — D/G strings and octave relationships
**Lessons:** D04 | **Prerequisites:** G-D1 | **Evidence:** Virtual fretboard selection and interval questions.

Pass when:
- At least 8 of 10 mixed four-string note-location and octave questions are correct in each of two shuffled rounds.
- Octave examples always identify the actual string/fret pair.
- Learner identifies the adjacent-string octave shape in standard tuning: two strings higher and two frets higher.

Failure action: compare one known note across adjacent strings, then return to mixed questions.

### G-D3 — Roots, fifths and octaves
**Lessons:** D05 | **Prerequisites:** G-D1; G-C2 recommended | **Evidence:** Knowledge and virtual fretboard selection.

Pass when:
- At least 8 of 10 root/fifth/octave identification and location items are correct in each of two shuffled rounds.
- Learner identifies the root in simple chord labels and locates defined fifth/octave targets.
- No question implies that a fifth is always five frets above the root.

Failure action: return to one root note, then locate its fifth using the taught interval and fretboard relationship.

### G-E1 — Short phrases and transitions
**Lessons:** E01–E04 | **Prerequisites:** G-B1, G-C2, G-D1 | **Evidence:** Phrase ordering, audio-measured note events, calibrated onset timing where available, and learner self-check.

Pass when:
- Learner correctly orders events in two project-authored practice phrases.
- Learner identifies the transition point between phrases.
- Learner completes the guided phrase and transition sequence at a self-selected comfortable tempo.
- Across two qualifying attempts, audio results meet the provisional 80% note-accuracy and 80% target-coverage thresholds. Onset timing is shown only when calibrated and is not a blocking criterion until validated.
- Learner completes the physical practice reflection.

This gate assesses only the audio dimensions reported. It does not assess physical technique or exact fingering.

Failure action: return to the shorter phrase, practise the transition alone, and rejoin only when ready.

### G-F1 — Live Forever guided arrangement completion
**Lessons:** F01–F05 | **Prerequisites:** Relevant A–E skills for each song section.

Pass when:
- All sections in the locally available beginner arrangement have been opened and their learning steps completed.
- Learner completes each section's note-location and rhythm preparation tasks.
- Learner completes all required section-joining steps.
- Learner completes one guided full-arrangement run-through and reflection.
- The audio engine records a full-run note-event report with correct, incorrect, missed and uncertain events. The provisional completion target is at least 80% note accuracy and 80% target coverage across the full run. If timing calibration is available, show onset timing separately; otherwise label it unavailable.
- A run with unavailable audio evidence may be recorded as guided completion, but must not be reported as an audio-verified run-through.

Report **Guided arrangement completed** alongside separate measured pitch and calibrated onset-timing results where available. Do not report "song mastered" or "played perfectly" based solely on audio note matching. Phase 1 does not assess physical technique, exact fingering or note-duration quality.

## 4. Unlocking and flexibility

- A gate controls progression only to material that genuinely depends on its prerequisites; it never blocks the tuner, free practice, revision or optional song exploration.
- Live Forever sections unlock individually when their own note, rhythm and technique prerequisites are available. Do not wait for every D/E enrichment lesson before exposing an accessible song section.
- Learners may preview later lessons while a prerequisite is incomplete. Explain the prerequisite rather than hiding the content.
- If a gate is blocked by unavailable hardware or an unimplemented device capability, explain why and allow unaffected learning to continue. In particular, lack of a bass/interface must not block pulse, rhythm theory, virtual fretboard learning, note-name quizzes or lesson previews.
- No calendar pacing, daily quota, streak or penalty for returning after a break.

## 5. Required progress evidence

Store each evidence item with:
- Source category: app-measured, knowledge-checked, learner-self-checked, guided-completion or not-assessed.
- Exercise/lesson and version.
- Attempt ID and timestamp.
- Hint-assistance state.
- Actual result and threshold, where applicable.
- Gate ID and gate-definition version.
- Whether the result is qualifying, non-qualifying, unavailable or blocked.

Do not store physical technique self-checks as measured mastered skills. Present verified knowledge and self-checked practical work separately.

## 6. Release blockers

1. Apply and audit lesson content against the [Bass Teaching Quality Standard](./BASS_TEACHING_QUALITY_STANDARD.md). Document unresolved technical uncertainty and use conservative wording rather than guessing. External bass-player feedback is welcome when available, but is not a release blocker.
2. Real bass/interface validation for tuner and practice note recognition, including low E1 and representative fretted notes.
3. Validate onset timing and latency on Mac and iPad. Disable timing-based blocking/claims on any uncalibrated platform.
4. Keep imported personal song arrangements/media local and out of the public source repository; no licensing subsystem is required.
5. Verify lesson and exercise IDs map to gate definitions.

# OpenOasis Bass Audio Engine — Phase 1 Specification

**Status:** Phase 1 implementation baseline  
**Owner:** OpenOasis Bass (reusable internal audio/practice engine)  
**Product integration:** Oasis Bass Coach  
**Platform priority:** Mac browser first; iPad Safari compatibility from the start

## 1. Purpose

Build one reusable, local-first audio engine that supports both tuner mode and practice mode. Tuner mode estimates stable pitch for tuning. Practice mode detects individual bass note events and compares them with a timed exercise or song-section target sequence.

Do not build the tuner as a dead-end feature and bolt exercise recognition on later. Share audio capture, signal conditioning, pitch estimation and diagnostics. Keep tuner presentation and exercise-event interpretation as separate consumers of the shared engine.

Phase 1 practice recognition is monophonic: the learner is expected to play one note at a time. Chords, polyphonic arrangements, automatic transcription and source separation are out of scope.

## 2. Phase 1 capabilities

- Select an audio input device and handle browser microphone permission.
- Display input level and diagnostics.
- Estimate fundamental pitch across the useful four-string bass range, including open E1 (~41.203 Hz).
- Produce confidence-qualified pitch observations.
- Detect note onsets and segment observations into individual note events.
- Convert confident pitch observations into MIDI note/note-name events.
- Compare detected events with target events in a visual exercise or song phrase.
- Classify target events as correct, incorrect, missed or uncertain.
- Detect likely extra/unmatched note events and report them separately.
- Measure onset timing deviation when the audio clock and target timeline are calibrated.
- Provide live visual feedback and a post-exercise report.

The tuner and exercise modes must be independently usable. The tuner must not need an exercise target; the exercise matcher must not treat every tuner frame as a separate played note.

## 3. What Phase 1 can and cannot verify

### It can verify, when confidence and calibration are sufficient

- The pitch detected in a played note event.
- Whether that pitch matches the target pitch.
- Whether a target note appears to have been played or was missed.
- Whether a detected note event appears early or late relative to the target, within validated timing limits.
- A sequence's note and onset-timing results, with uncertain events excluded from definitive correct/incorrect totals.

### It cannot reliably verify from a single mono bass input

- Which physical string or fret produced a pitch when the same pitch exists at multiple positions.
- Which finger was used.
- Hand posture, wrist angle, thumb placement or fretting pressure.
- Whether the learner's technique is physically efficient or safe.
- Whether unwanted string noise is specifically caused by poor muting rather than another sound or signal artefact.
- Whether a note was held for its exact intended duration in the initial Phase 1 scoring model.
- Chord accuracy or simultaneous multi-note playing.

Do not present pitch recognition as proof of correct fingering or technique. Do not label every unmatched transient as a definite extra bass note; retain confidence and uncertainty.

## 4. Signal pipeline

```text
Bass -> instrument cable -> audio interface -> browser input
     -> signal conditioning / level diagnostics
     -> pitch estimation (continuous frames)
     -> confidence + voiced-state filtering
     -> onset detection / event segmentation (practice mode)
     -> note-event stream
     -> target matcher and deterministic scorer
     -> live feedback and attempt report
```

- Use Web Audio APIs and prefer AudioWorklet for processing that must not block the UI.
- Keep audio processing local. Do not stream raw audio to an LLM or external knowledge service.
- Keep capture, DSP, pitch-to-note conversion, onset detection, target matching and UI behind explicit module boundaries.
- Keep the DSP implementation replaceable. Select an algorithm (for example YIN or McLeod Pitch Method, potentially with a complementary onset detector) based on measured bass performance, not preference alone.
- Account for bass fundamentals, strong harmonics, attack transients, low signal level, clipping, hum, background noise and silence.
- Use timestamps from a consistent audio/performance clock. Document conversion to the exercise timeline and any scheduling latency.
- Avoid doing heavy FFT/DSP work on the main UI thread.

## 5. Pitch observations and note events

Pitch frames are continuous estimates, not individual played notes. The engine must not score every frame as a separate note.

A note event should be emitted only when onset/segmentation logic has sufficient evidence. Include start timestamp, best-supported MIDI pitch and frequency, pitch confidence, onset confidence, event duration if measurable (diagnostic only in Phase 1), and quality/uncertainty flags.

The event detector must handle:
- A note attack followed by a stable sustain.
- Repeated notes at the same pitch (a new onset must be detectable).
- Legato or overlapping pitch transitions as uncertain where segmentation cannot separate them.
- Silence and low-level noise without phantom notes.
- Pitch transitions and harmonic jumps without emitting spurious events.

## 6. Matching and scoring

The target matcher compares note events with an exercise timeline.

- Match by MIDI pitch first. A pitch match does not prove the correct string/fret position.
- Use confidence gates; low-confidence events become **uncertain**, not incorrect.
- Match target and detected events in sequence order, using the exercise timeline and configured event windows. Note-pitch matching may operate without timing calibration; calibration is required for reporting absolute onset-timing accuracy. Do not greedily assign one detected event to multiple targets.
- A target with no qualifying event after its configured matching window may be classified **missed**.
- A confident event with a different pitch in the target window may be **incorrect**.
- Unmatched confident events may be classified **extra/unmatched**, with conservative wording.
- Onset timing error is detected onset minus target onset. Only score it after validating capture and scheduling latency on the target browser/device.
- Accuracy and timing are separate measures. Do not hide a weak dimension inside one opaque score.
- Pitch tolerance, confidence, event matching window, miss window and timing tolerance are configurable per exercise and versioned. Initial values are provisional until tested with a real bass and interface. Initial progression target is 80% note accuracy with at least 80% target coverage across qualifying attempts; validate or adjust this after the real-bass pilot.
- Never score low-confidence or uncalibrated measurements as definitive failures.

### Initial report fields

- Target note count.
- Confident correct note count.
- Confident incorrect note count.
- Missed note count.
- Uncertain event/target count.
- Extra/unmatched event count where confidence supports it.
- Note accuracy percentage = correct / (correct + incorrect + missed) × 100. Exclude uncertain targets and unmatched extras from this percentage and display their counts separately.
- Target coverage percentage = (correct + incorrect + missed) / total target notes × 100. Show coverage beside accuracy so a high score based on very few assessed notes cannot mislead.
- Median and/or mean absolute onset timing error only when calibrated.
- Attempt duration and completion state.

The UI must explain what was measured and what was not. Do not report a global "playing quality" score.

## 7. Duration and technique: later increments

Phase 1 may collect note-event duration as diagnostic data, but must not grade note duration as a pass/fail criterion until segmentation, note-off estimation and latency have been validated across realistic playing styles.

Advanced note-duration assessment, detailed articulation, muting/string-noise analysis, technique assessment, wait mode and richer phrase analysis are later increments. Audio-only data must never be used to claim that hand technique is correct.

## 8. Calibration and validation

Required test matrix:
- Four open strings E1/A1/D2/G2.
- Fretted notes across a useful beginner range.
- Repeated same-pitch notes.
- Adjacent semitone changes.
- Notes with strong second harmonics.
- Soft and strong attacks.
- Sustained notes and short notes.
- Silence, room noise, hum and clipping.
- Clean and deliberately imperfect note sequences.
- Different input levels and sample rates.
- Mac target browser and iPad Safari.

Record hardware, interface, instrument, browser, OS, sample rate, buffer/worklet configuration where available, test sequence, expected and detected pitches, confidence, onset timing error, latency, failures and screenshots/logs where useful.

Synthetic tones and generated test signals are essential for repeatable unit/integration tests, but do not replace real bass/interface validation. If hardware is unavailable, mark hardware validation BLOCKED/NOT RUN.

## 9. Browser and UX behaviour

- Explain that the learner should connect the bass through an interface and select the interface input, not a laptop microphone where avoidable.
- Handle permission denied, no device, device unplugged, unsupported browser, audio context suspended, silent input, clipping and low signal.
- Show a clear signal meter and input health state.
- Let the learner run a short input check before starting an exercise.
- Provide calibration/latency check before timing-based scoring.
- Do not use Bluetooth monitoring latency as the reference for input timing; timing must be measured from the captured input clock.
- Support wired headphones for monitoring; do not require live software monitoring if the interface can provide direct monitoring.
- Never block lessons, theory, fretboard learning or visual practice solely because audio hardware is unavailable.

## 10. AI boundary

The DSP engine and deterministic matcher own all measurements and classifications. The AI tutor may explain a supplied attempt report, identify patterns across measured attempts and recommend a focused exercise. It must not inspect raw audio, invent note events, change scores or infer physical technique.

## 11. Phase 1 acceptance criteria

- Tuner and practice mode share a stable, documented audio capture foundation.
- Tuner can show confidence-qualified pitch and cents deviation.
- Practice mode can produce individual note events from a real monophonic bass input.
- Matching correctly distinguishes correct, incorrect, missed and uncertain events in controlled tests.
- Timing feedback is disabled or labelled unavailable until device/browser latency calibration passes.
- Real bass/interface tests include E1 and representative fretted notes.
- No physical technique, exact fingering, muting quality or note-duration mastery claims are made.
- Audio processing works without AI or Open Notebook.
- UI remains responsive during capture and processing.
- All unsupported or uncertain conditions are communicated honestly.

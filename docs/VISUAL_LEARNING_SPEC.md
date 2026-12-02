# Visual Learning and Practice Interface Specification

**Status:** Proposed design baseline  
**Scope:** Phase 1  
**Parent:** [Master Specification](./MASTER_SPEC.md)  
**Learning model:** [Learning Experience](./LEARNING_EXPERIENCE.md)  
**Exercise rules:** [Exercise Engine](./EXERCISE_ENGINE_SPEC.md)

## 1. Design objective

The interface must make abstract bass concepts visible and turn each instruction into a clear physical action. It is a teaching instrument, not a decorative dashboard or a scrolling tablature player.

The learner should always be able to answer:
1. What am I learning?
2. What do I need to do with my bass?
3. Where should I look on the fretboard?
4. How do I know what the app has actually checked?
5. What should I do next?

Mac is the primary development and initial practice platform. Layouts must also work on iPad Safari with touch input and landscape/portrait adaptation. The active practice view should be usable while the learner is holding a bass.

## 2. Global visual language

- Use consistent string order and tuning labels: E, A, D, G.
- Always label strings by note name and, where useful, string number (4 to 1).
- Use note names plus octave where ambiguity is possible (for example E1).
- Never communicate correctness, sharp/flat, or status using colour alone; pair colour with text, icon or shape.
- Distinguish **target**, **learner selection**, **measured input**, and **explanation** as separate visual states.
- Do not display a measured-input state when no measurement exists.
- Keep the number of simultaneous visual instructions low. Highlight one primary target at a time unless the exercise explicitly compares a small group.
- Animations must be purposeful, brief and reducible; never use motion as the only way to convey a change.
- Use large controls and readable note labels. Avoid requiring precision mouse movement during practice.

## 3. Core fretboard visualisation

### 3.1 Geometry and orientation

- Render four strings and at least 12 frets, with a responsive horizontal scroll or compact layout where necessary.
- Show open string positions and fret numbers clearly.
- Default orientation should resemble looking down at a bass neck while playing, with the nut/open-string end on the left for a right-handed layout.
- Keep note mapping independent from display orientation so a future left-handed mode changes presentation only.
- The fretboard model must use standard tuning E1-A1-D2-G2 by default and calculate note/octave from string plus fret. Do not hardcode a handful of lesson-specific note positions.
- Verify every string/fret combination against unit tests, including octave boundaries and enharmonic display policy.

### 3.2 Highlight states

Support distinct states:
- **Target:** the string/fret the learner is being asked to find.
- **Hint:** a revealed location after the learner requests help.
- **Selected:** a location the learner taps/clicks on the virtual fretboard.
- **Reference:** a previously taught or comparison note.
- **Detected:** a pitch event recognised from the bass input during an audio-assisted exercise. Show confidence/uncertainty clearly; do not imply this identifies the physical string/fret when the same pitch exists in multiple positions.

Target and hint markers must remain visually distinct. A hint must not be presented as evidence that the learner found the note independently.

### 3.3 Progressive assistance

A fretboard task should support a gradual help sequence:
1. Ask for the note name or target location.
2. Allow the learner to think and explore.
3. Offer a clue (string, neighbouring note, or semitone relationship).
4. Reveal the exact position on request or after a configurable number of unsuccessful attempts.
5. Explain the note's location and relationship to nearby notes.
6. Offer a similar retrieval question later without the highlight.

Do not force a countdown. Learners can reveal help immediately; assistance is instructional, not punitive.

## 4. Visual exercise player

The Phase 1 player is a simple guided sequence display, not a scrolling tab renderer.

It should include:
- Exercise title and one-sentence objective.
- A concise instruction panel with a replayable demonstration.
- Target note/sequence cards with string, fret, note and rhythmic value where relevant.
- A linked fretboard highlight.
- Metronome controls and count-in when relevant.
- Progress through the exercise sequence.
- Pause, resume, restart and exit controls.
- A self-check panel for physical technique the app cannot measure.
- A clear statement of the evidence being collected for the exercise.

For a note-finding exercise, the learner can select a fretboard location and receive deterministic correctness feedback. For an audio-assisted playing exercise, the app compares detected pitch events with the target sequence and reports confidence-aware results. It cannot confirm exact string/fret/finger choice where the same pitch exists at multiple positions, or assess physical technique.

### 4.1 Assistance modes

- **Learn mode:** show note names and helpful labels.
- **Guided mode:** show the current target and relevant fretboard location after a hint.
- **Recall mode:** hide some labels and ask the learner to retrieve the information.
- **Song practice mode:** show the current phrase/section, note targets and rhythm with adjustable tempo.

Learn, guided and recall modes are display/teaching modes. Song practice mode may also use the shared audio engine to show detected pitch events and measured results when an input is connected and signal confidence is sufficient.

## 5. Rhythm and metronome display

- Show a clear count-in before the exercise starts.
- Represent beat position and subdivision with both position and text/number.
- Distinguish quarter notes, eighth notes and rests with a legend before asking the learner to use them.
- Make tempo visible in BPM and provide sensible slower practice settings.
- Let the learner stop or pause immediately.
- Provide visual beat indication in addition to audio clicks.
- Support reduced motion and a non-flashing alternative.
- If tap timing is measured, label the result as tap timing, not bass-playing timing.
- Do not visually mark a beat as "correctly played on bass" in Phase 1.

## 6. Tuner visualisation

The tuner is a genuine Phase 1 measured-input feature and must be visually distinct from simulated fretboard guidance.

Display:
- Detected note and octave.
- Frequency in Hz.
- Cents deviation from the selected reference pitch.
- Flat / in tune / sharp state using text and a needle or equivalent.
- Confidence/quality state and input-level meter.
- Selected audio device and permission/error status.
- Reference labels for E1, A1, D2 and G2.

When confidence is low, show "Listening — pluck one string and let it ring" or "Signal unclear"; do not show a confident note estimate. Do not confuse a tuner reading with proof of technique.

## 7. Lesson visual structure

Each lesson view should follow a consistent hierarchy:
1. Lesson title and intended skill.
2. Short explanation, ideally one concept per segment.
3. Diagram or demonstration where it materially helps.
4. Specific action for the learner.
5. Practice task or knowledge check.
6. Common mistake and correction.
7. Summary and next step.

Use collapsible or sequential content for optional deeper explanation. Do not put long theory passages in the active practice screen.

## 8. Responsive behaviour and input

### Mac / desktop
- Use available width for a clear fretboard and exercise timeline.
- Keep primary exercise controls visible without excessive scrolling.
- Support keyboard shortcuts only where they are discoverable and do not conflict with browser behaviour.

### iPad
- Support touch targets of at least 44 CSS pixels where practical.
- Ensure the fretboard remains usable in landscape and portrait.
- Avoid hover-only help.
- Keep controls reachable when the device is held near the instrument.
- Test Safari audio permission and device selection separately from visual viewport tests.

### Accessibility
- Semantic headings and labelled controls.
- Keyboard navigation and visible focus.
- Adequate contrast.
- Screen-reader labels for note, string, fret, beat and tuner state.
- Text/status alternatives for all colour-coded states.
- Reduced-motion preference.
- Do not use rapid flashing.
- Preserve progress if the learner changes orientation or the view reflows.

## 9. Required UI states

Every interactive component must design and test:
- Initial / not started.
- Active.
- Paused.
- Completed.
- Incorrect selection (where a deterministic answer exists).
- Hint requested / hint revealed.
- No signal / permission denied / device disconnected (tuner).
- Low confidence / noisy input (tuner).
- Error and recovery.
- Narrow viewport / orientation change.

## 10. Acceptance tests

1. Fretboard displays correct note names and octaves for all tested strings/frets.
2. Target, hint and learner-selected positions are visually distinguishable.
3. A hint never counts as independent learner success.
4. A physical playing prompt does not display a fabricated detected note.
5. Note-finding tasks provide deterministic feedback from the learner's virtual selection.
6. Rhythm view shows count-in, beat and subdivision accessibly.
7. Tuner clearly distinguishes reliable readings from silence/noisy/low-confidence input.
8. All critical actions work by keyboard or touch as appropriate.
9. No correctness state relies on colour alone.
10. Core exercise layouts remain usable at Mac and iPad breakpoints.
11. Pause/resume/reflow does not lose exercise state.
12. Reduced-motion mode removes nonessential animation.

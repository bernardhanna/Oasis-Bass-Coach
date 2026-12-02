# Lesson Catalogue and Teaching Specification — Oasis Bass Coach Phase 1

**Status:** Proposed content baseline  
**Parent:** [Master Specification](./MASTER_SPEC.md)  
**Curriculum map:** [Mastery-Based Curriculum](./CURRICULUM.md)  
**Learning UX:** [Learning Experience Specification](./LEARNING_EXPERIENCE.md)

This catalogue turns the curriculum modules into teachable units. Lesson IDs are stable content identifiers. The order below is the recommended prerequisite path, not a calendar schedule. The learner may repeat any lesson and may revisit earlier material at any time.

## 1. Teaching and safety rules

### 1.1 Physical teaching

The app must teach the learner what to do with the actual instrument. Fretboard diagrams alone are not sufficient. Every practical lesson should include:
- Instrument position and hand setup.
- A concise demonstration or annotated visual.
- A short physical task performed on the learner's bass.
- A self-check describing what correct movement and sound should feel/look like.
- Common faults and one corrective action at a time.
- A slower or easier variation.
- A clear stop condition if the learner experiences pain, numbness or persistent strain.

Do not encourage the learner to squeeze harder to solve every buzzing note. Teach minimum effective fretting pressure, placement just behind the fret, relaxed thumb support and checking setup/action if buzzing persists despite sound technique. Avoid medical or instrument-repair diagnosis.

### 1.2 What Phase 1 can verify

Phase 1 can objectively verify:
- Quiz and note-identification answers.
- Correct fretboard mapping in app interactions.
- User completion of guided steps.
- Metronome/tap tasks to the extent the app measures the taps.
- Tuner frequency and tuning indication.

Phase 1 can objectively assess confidence-qualified note pitches and, after calibration, note-onset timing during audio-required exercises. It cannot reliably verify:
- Which physical string/fret was used where the same pitch is available at multiple positions.
- Whether finger placement, plucking mechanics, posture or hand tension are physically correct.
- Muting quality or the cause of unwanted string noise.
- Exact note duration.

Use audio-measured labels only for detected pitch/onset evidence. Provide structured self-checks for physical technique and label them learner-reported. Do not convert a checkbox into an observed skill score.

### 1.3 Lesson pattern

Each lesson follows:
1. **Understand:** explain one main concept.
2. **See it:** show a diagram, short animation or authored demonstration.
3. **Try it:** give a practical bass task.
4. **Check it:** use an app interaction or clearly labelled self-assessment.
5. **Apply it:** use the skill in a short musical context.
6. **Reflect:** record confidence and recommend a next step.

Use short sections, plain language and progressive disclosure. Explain terms such as fret, root, octave, pulse and muting when first introduced.

## 2. Module A — Instrument foundations

### A01 — Meet your bass

**Prerequisites:** None.  
**Objective:** Identify the instrument's main parts and understand the four-string layout.

Teach:
- Body, neck, headstock, bridge, pickups, controls, frets and strings.
- The standard four-string order from lowest/thickest to highest/thinnest: E, A, D, G.
- The learner's view while holding the instrument versus the app's fretboard view.
- Difference between a string and a fret.

Exercises:
- Label the parts on an instrument diagram.
- Order the four strings by pitch/thickness.
- Select the string named by the coach.
- Locate the bridge, neck and tuning machines on an annotated illustration.

Common mistakes:
- Confusing the physical top string in a diagram with the lowest-pitched string.
- Reversing string order.
- Calling frets the strings.

Mastery evidence:
- Correctly label all required parts and order E-A-D-G in two separate question sets.
- Learner confirms they can locate the corresponding parts on their own instrument.

### A02 — Connect and tune your bass

**Prerequisites:** A01.  
**Objective:** Connect the instrument and tune each open string to standard E-A-D-G.

Teach:
- Signal chain: bass → instrument cable → audio interface → computer.
- Select the interface input, grant browser permission and set an appropriate input level.
- Pluck one open string at a time and allow it to ring.
- Read note name, octave, frequency and cents deviation.
- Turn the correct tuning machine in small increments; re-pluck and re-check.
- Tune down below the target before tuning upward gently to pitch, where practical.
- Avoid turning a tuning machine aggressively or continuing if string tension feels abnormal.

Exercises:
- Guided connection checklist.
- Identify which open-string target is displayed.
- Tune E1, A1, D2 and G2 individually.
- Tuner troubleshooting scenarios: no signal, wrong input, noisy signal, unstable reading.

Common mistakes:
- Plucking multiple strings at once.
- Muting the string before the tuner stabilises.
- Selecting the computer microphone instead of the interface.
- Reading a harmonic or unstable transient as the fundamental.
- Turning the wrong tuning machine.

Mastery evidence:
- Tuner obtains stable, high-confidence readings close to each target on two complete passes, using a provisional ±5-cent target.
- Learner correctly matches each tuning machine to its string.
- If the real instrument/interface is unavailable, this is blocked or incomplete, never passed using synthetic tones.
- Hardware acceptance must be validated on the real bass, especially low E1.

### A03 — Position, posture and instrument support

**Prerequisites:** A01.  
**Objective:** Set up the bass so both hands can move without unnecessary tension.

Teach:
- Seated and standing instrument support.
- Strap height as a comfort and reach choice, not a style rule.
- Keep shoulders relaxed; avoid supporting the entire instrument with the fretting hand.
- Keep wrist position reasonably neutral and avoid extreme bends.
- Support the neck with a relaxed thumb rather than a crushing grip.
- Adjust chair/strap and instrument angle for comfortable access.

Exercises:
- Guided seated setup checklist.
- Guided standing setup checklist.
- Reach the first few frets without lifting the shoulder or twisting the wrist excessively.
- Learner records which setup is most comfortable.

Common mistakes:
- Bass neck dropping so low that the wrist bends sharply.
- Supporting the neck by gripping tightly.
- Raising the shoulder to reach notes.
- Holding the instrument rigidly.

Mastery evidence:
- Learner completes the setup checklist and reports comfortable access to the first several frets.
- This is a self-check only; the app must not claim posture analysis.

### A04 — Open strings and controlled plucking

**Prerequisites:** A01, A03.  
**Objective:** Produce a deliberate open-string note with a consistent plucking motion.

Teach:
- Resting-hand options and thumb anchoring, without forcing one universal style.
- Begin with one comfortable plucking finger; introduce systematic index/middle alternation in B01.
- Use a small, controlled movement rather than aggressively snapping the string.
- Allow the string to ring, then stop it deliberately.
- Start at a low, comfortable volume.

Exercises:
- Play each open string individually, one at a time.
- Play four evenly spaced open notes using one comfortable plucking finger.
- Practise starting and stopping a note deliberately.
- Add a slow metronome only after the learner can produce and stop an open note comfortably.

Common mistakes:
- Pulling the string too far away from the body.
- Striking the string hard to make it audible.
- Using only one finger without noticing.
- Accidentally touching adjacent strings.
- Letting every note ring into the next exercise.

Mastery evidence:
- Learner completes the movement checklist and can produce a controlled series of open notes by self-assessment.
- App can verify the exercise instructions and metronome task, not the bass tone itself.

### A05 — First fretted notes

**Prerequisites:** A03, A04.  
**Objective:** Fret and release a note with efficient pressure and understand why fret position matters.

Teach:
- Press the string just behind the fret wire, not directly on top of it or halfway between frets.
- Use the fingertip and keep the finger curved where comfortable.
- Apply only enough pressure for a clear note.
- Keep the thumb relaxed behind the neck as a support.
- Release pressure when moving; do not drag or squeeze unnecessarily.
- Buzzing can have several causes, including placement, pressure and instrument setup.

Exercises:
- Fret a small set of notes on the E string.
- Release and repeat each note slowly.
- Move between two adjacent frets.
- Use a mirror or self-view to check finger placement if available.
- Compare the learner's result against a written clean-note checklist.

Common mistakes:
- Pressing too far behind the fret.
- Pressing directly on the fret wire.
- Squeezing with the whole hand.
- Collapsing the wrist or thumb.
- Assuming more pressure always fixes buzzing.

Mastery evidence:
- Learner correctly identifies fret/string targets in the app and completes the physical self-check.
- Audio-assisted exercise checks whether the expected pitch event was detected; it cannot confirm the exact physical fret/string or hand technique.

## 3. Module B — Plucking and fretting coordination

### B01 — Alternating index and middle fingers

**Prerequisites:** A04.  
**Objective:** Develop a repeatable two-finger plucking pattern.

Teach:
- Index-middle-index-middle alternation.
- Keep the movement small and relaxed.
- Avoid allowing the unused finger to catch or strike the string.
- Start slowly; consistency is more important than speed.

Exercises:
- Alternation on open E, then A.
- Four notes per string with a slow count.
- Change strings while maintaining alternation.
- Learner says or taps “one-and-two-and” while alternating.

Common mistakes:
- Repeating the index finger unintentionally.
- Large, tense finger movements.
- Increasing speed before movement is controlled.

Mastery evidence:
- Learner completes an audio-assisted sequence with the expected pitches detected and passes a sequence-order quiz.
- The app does not infer index/middle finger alternation from pitch events; physical alternation remains self-reported.

### B02 — Fretting-hand finger placement and movement

**Prerequisites:** A05.  
**Objective:** Use more than one fretting finger without squeezing or stretching unnecessarily.

Teach:
- Assigning fingers to nearby frets as a starting exercise, not a rigid rule for every musical passage.
- Keeping unused fingers close to the strings.
- Moving the hand as a unit when a position change is required.
- Choosing a comfortable fingering when hand size or stretch makes a pattern difficult.

Exercises:
- Two-fret and three-fret patterns on one string.
- Place and release fingers one at a time.
- Slow ascending and descending sequence.
- Identify the correct finger/fret suggestion in a diagram.

Common mistakes:
- Stretching beyond a comfortable range.
- Lifting every finger high off the fretboard.
- Treating one fingering system as mandatory for all songs.

Mastery evidence:
- Learner maps target notes to correct fret positions and completes a physical comfort checklist.
- Do not grade physical dexterity from app taps.

### B03 — Two-hand coordination

**Prerequisites:** B01, B02.  
**Objective:** Coordinate a fretting action with a pluck.

Teach:
- Prepare the fretting finger just before the pluck.
- Keep movements small.
- Practise one note at a time before combining notes.
- Stop and reset if both hands become tense.

Exercises:
- Fret one note, pluck, release.
- Alternate between two fretted notes.
- Play a four-note sequence with a count-in.
- Use a visual “prepare → pluck → release” animation.

Common mistakes:
- Plucking before the fretting finger is in place.
- Moving both hands excessively.
- Holding notes longer than instructed and losing the pulse.

Mastery evidence:
- Learner completes the ordered coordination steps and correctly sequences the action in an interactive task.
- Actual simultaneous hand coordination remains self-assessed.

### B04 — String crossing

**Prerequisites:** B01, B03.  
**Objective:** Move between adjacent strings without losing plucking control.

Teach:
- Plan the next string before moving.
- Use a small, controlled plucking-hand movement.
- Maintain alternating fingers across string changes.
- Practise adjacent strings before skipping strings.

Exercises:
- E-to-A and A-to-D changes.
- Descending and ascending two-string patterns.
- Three-string patterns at a slow tempo.
- Identify the next string in a displayed sequence.

Common mistakes:
- Hitting the neighbouring string.
- Restarting the plucking-finger alternation after every string change.
- Making a large arm movement.
- Rushing the transition.

Mastery evidence:
- Correctly complete the app's string-sequence and order tasks twice.
- Learner uses the physical self-check to confirm clean movement.

### B05 — Muting and controlling unwanted string noise

**Prerequisites:** A04, B01, B04.  
**Objective:** Understand why unused strings must be controlled and practise basic muting approaches.

Teach:
- Bass strings can continue vibrating after the intended note.
- Fretting-hand fingers can lightly contact strings that should remain silent.
- Plucking-hand thumb or unused fingers may help control lower or adjacent strings depending on technique.
- Muting is coordinated and context-dependent; there is no single hand position for every phrase.
- Stop a note deliberately before moving to a new exercise.

Exercises:
- Identify which strings should be silent in a diagram.
- Practise playing one open string and deliberately stopping it.
- Practise a slow two-string change with a muting checklist.
- Compare a described “ringing strings” scenario with a controlled one.

Common mistakes:
- Pressing unused strings down rather than lightly touching them.
- Muting the intended note accidentally.
- Trying to solve all unwanted noise with only one hand.
- Rushing string changes.

Mastery evidence:
- Learner passes muting concept checks and completes the physical self-review.
- The app must not claim to hear or score muting quality in Phase 1.

## 4. Module C — Pulse, rhythm and timing

### C01 — Find and count the pulse

**Prerequisites:** A04.  
**Objective:** Understand pulse as the regular beat underlying music.

Teach:
- Pulse is the steady beat, not necessarily every note.
- Count evenly: 1, 2, 3, 4.
- Start with tapping or counting before playing.
- Explain tempo in beats per minute (BPM).

Exercises:
- Tap along with a visible pulse.
- Choose which of two pulse patterns is steady.
- Count four-beat groups.
- Change the metronome tempo and describe which is faster.

Common mistakes:
- Counting only when a note is played.
- Accelerating during a repeated pattern.
- Confusing BPM with the number of notes in a bar.

Mastery evidence:
- Complete two measured tap sequences within configured tolerance and pass pulse/BPM questions.

### C02 — Metronome and count-in

**Prerequisites:** C01.  
**Objective:** Start an exercise in time and maintain a chosen tempo.

Teach:
- Metronome beat, count-in and tempo controls.
- Wait for the count-in before starting.
- Choose a tempo at which the task feels controlled.
- If lost, stop, listen to the pulse and re-enter at the next count-in.

Exercises:
- Follow a four-beat count-in.
- Tap on each beat.
- Start a visual note sequence after the count-in.
- Select a sensible slower tempo for a difficult pattern.

Common mistakes:
- Starting before the count-in finishes.
- Treating the metronome as something to chase.
- Increasing tempo when accuracy is falling.

Mastery evidence:
- Correctly follow count-ins and complete two measured tap exercises at the selected tempo.

### C03 — Quarter notes and eighth notes

**Prerequisites:** C02.  
**Objective:** Understand one note per beat versus two evenly spaced notes per beat.

Teach:
- Quarter note: one event per beat in the introductory 4/4 examples.
- Eighth notes: two evenly spaced subdivisions per beat.
- Count eighths as “1-and-2-and-3-and-4-and”.
- Show notation and a visual beat grid together.

Exercises:
- Match note symbols to beat-grid patterns.
- Tap quarter notes.
- Tap eighth-note pairs.
- Alternate one bar of quarter notes and one bar of eighth notes.

Common mistakes:
- Uneven spacing between eighth notes.
- Doubling the tempo instead of dividing each beat.
- Confusing note duration with how often a new note begins.

Mastery evidence:
- Correctly classify patterns and complete measured quarter/eighth tap sequences twice.

### C04 — Rests, note duration and simple patterns

**Prerequisites:** C03.  
**Objective:** Understand that silence is part of rhythm and distinguish note starts from note lengths.

Teach:
- A rest is an intentional silence.
- A note may ring for part of a beat or be stopped before the next note.
- Count through rests; do not stop counting.
- Introduce simple one-bar and two-bar patterns.

Exercises:
- Identify rests in a beat grid.
- Tap a pattern containing rests.
- Follow a visual note-on / rest sequence.
- Practise counting continuously through silence.

Common mistakes:
- Skipping the beat during a rest.
- Letting a note ring through a written rest.
- Confusing the length of a note with the timing of the next note.

Mastery evidence:
- Correctly read the patterns and complete two measured tap tasks including rests.

## 5. Module D — Fretboard and musical foundations

### D01 — Fretboard orientation and semitones

**Prerequisites:** A01, A05.  
**Objective:** Understand string, fret, note and the one-semitone-per-fret relationship.

Teach:
- Open string is fret 0.
- Each fret raises pitch by one semitone.
- Moving toward the body raises pitch.
- The same note name can appear in more than one position.
- String/fret position and pitch are related but are not interchangeable concepts.

Exercises:
- Select a string and fret to highlight.
- Move one fret higher/lower and identify the pitch direction.
- Match a fretboard position to its note name.
- Explore the same pitch in two positions where available.

Common mistakes:
- Counting the nut as fret 1.
- Assuming every fret is a whole tone.
- Assuming one note has only one fretboard location.

Mastery evidence:
- Correctly answer string/fret/semitone questions and complete a position-mapping task.

### D02 — Natural notes on the E string

**Prerequisites:** D01.  
**Objective:** Locate a selected set of natural notes on the lowest string.

Teach:
- E open string and the note sequence along the string.
- Natural notes and the locations of sharps/flats between many natural notes.
- Use note names with octave labels where helpful.
- Learn a manageable group first; do not overload the beginner with the whole neck at once.

Exercises:
- Find named natural notes on the E string.
- Fill missing note labels on a fretboard.
- Randomised note-location quiz.
- Guided “find, say, confirm” practice.

Common mistakes:
- Skipping the E-to-F and B-to-C semitone relationships.
- Counting frets inconsistently.
- Memorising fret numbers without connecting them to note names.

Mastery evidence:
- Locate the defined E-string natural-note set in two shuffled question rounds.

### D03 — Natural notes on the A string

**Prerequisites:** D02.  
**Objective:** Transfer note-finding knowledge to the A string.

Teach:
- A open string and natural-note sequence.
- Similar semitone pattern across strings.
- Compare matching note names across E and A strings.

Exercises:
- Find target notes on A.
- Compare a note on E with the same note on A where available.
- Mixed E/A string note quiz.
- Simple two-string note sequence.

Common mistakes:
- Reusing E-string fret numbers without recalculating.
- Confusing string number with note octave.

Mastery evidence:
- Find a defined set of notes across E and A strings in two shuffled rounds.

### D04 — D and G strings; octaves

**Prerequisites:** D03.  
**Objective:** Extend note finding to all four strings and recognise octave relationships.

Teach:
- D and G open-string references.
- Octave means the same note name at a higher or lower pitch.
- In standard E-A-D-G tuning, show the adjacent-string octave shape: move two strings higher and two frets higher (for example, E-string fret 3 to D-string fret 5).
- Explain that the shape changes for non-adjacent string pairs; always name both strings and frets.

Exercises:
- Find target notes on D and G.
- Match octave pairs on the fretboard.
- Identify which of two notes is higher.
- Mixed four-string note-location challenge.

Common mistakes:
- Treating octave as “eight frets” in every situation.
- Applying an adjacent-string octave shape to a non-adjacent string pair.
- Mixing up string order.

Mastery evidence:
- Correctly locate mixed-string targets and identify octave pairs in two question rounds.

### D05 — Roots, fifths and simple bass movement

**Prerequisites:** D01, C03, D02.  
**Objective:** Understand the root as the tonal anchor and use fifths/octaves in simple bass patterns.

Teach:
- Root note as the note naming the chord/harmony in a basic example.
- Fifth as a common supporting chord tone.
- Octave as the same note name at a different register.
- Bass lines often connect harmony and pulse; do not imply every song uses only roots.
- Demonstrate a generic original root/fifth/octave exercise.

Exercises:
- Identify the root in a simple chord label.
- Find root, fifth and octave targets on the fretboard.
- Play/visualise a generic root-fifth pattern.
- Match simple chord labels to root-note targets.

Common mistakes:
- Assuming the fifth is always five frets above the root.
- Confusing scale degrees with fret numbers.
- Treating the exercise as a transcription of a commercial song.

Mastery evidence:
- Pass note-relationship and fretboard-location tasks and complete the guided generic pattern.

## 6. Module E — Phrases and musical movement

### E01 — From notes to a phrase

**Prerequisites:** B03, C04, D01.  
**Objective:** Understand a phrase as a short musical idea with a beginning, shape and ending.

Teach:
- Combine note targets and rhythm into a short phrase.
- Count the phrase in bars.
- Repeat a phrase slowly and consistently.
- Listen for the space between phrases.

Exercises:
- Arrange note events into the correct order.
- Follow a two-bar visual sequence.
- Count phrase start and finish.
- Practise a project-authored generic phrase with metronome guidance.

Common mistakes:
- Treating every note as an isolated event.
- Losing the count between bars.
- Playing through rests.

Mastery evidence:
- Correctly order the phrase and complete its guided metronome/tap representation.

### E02 — Position changes and efficient movement

**Prerequisites:** B02, B04, D01.  
**Objective:** Move between fretboard areas without unnecessary tension.

Teach:
- Prepare the destination before moving.
- Release excess pressure while shifting.
- Avoid dragging a fretting finger noisily unless a slide is intended.
- Use the most comfortable fingering for the phrase.

Exercises:
- Two-position movement diagram.
- Slow target-to-target fretboard sequence.
- Identify when a position shift is required.
- Learner self-check for relaxed movement.

Common mistakes:
- Squeezing while shifting.
- Reaching with a twisted wrist.
- Moving farther than necessary.

Mastery evidence:
- Correctly identify the target positions and complete a physical self-check. No physical movement scoring in Phase 1.

### E03 — Slides and introductory articulation

**Prerequisites:** A05, E02.  
**Objective:** Understand a slide as a continuous movement between two fretted pitches.

Teach:
- Start and destination notes.
- Maintain enough contact for the pitch to travel without excessive force.
- Distinguish a slide from two separately plucked notes.
- Introduce hammer-ons and pull-offs as concepts only if the learner is comfortable; they are optional extensions, not progression blockers.

Exercises:
- Label start and end points of a slide.
- Follow a slide animation on the fretboard.
- Identify which notation symbol represents the introduced articulation.
- Optional physical slow slide self-practice.

Common mistakes:
- Pressing too hard during a slide.
- Confusing a slide with a string bend.
- Rushing the movement.

Mastery evidence:
- Correctly interpret the articulation and its target positions. Physical execution is self-assessed.

### E04 — Joining phrases and controlled tempo development

**Prerequisites:** E01, E02, C02.  
**Objective:** Connect two short phrases and understand how to increase tempo safely.

Teach:
- Practise each phrase separately before joining.
- Identify the transition beat.
- Start below target tempo.
- Increase tempo in small steps only when the phrase remains controlled.
- Reduce tempo again if errors or tension increase.

Exercises:
- Phrase A, phrase B, then A+B.
- Identify the transition point.
- Select a slower practice tempo.
- Build a learner-controlled tempo ladder.

Common mistakes:
- Increasing speed after one successful attempt.
- Stopping between phrases when the music should continue.
- Sacrificing clean movement for speed.

Mastery evidence:
- Complete the app's phrase-order and transition tasks and document a comfortable practice tempo. Bass execution remains self-assessed.

## 7. Module F — Live Forever learning pathway

**Prerequisites:** A01–A05 and the relevant B/C/D skills for each song phrase.  
**Content requirement:** This is a personal-use project; support locally imported/user-provided and project-authored beginner arrangements. Do not build a commercial licensing subsystem. Keep imported commercial tab/audio files local and out of the public source repository; do not redistribute them.

The song should be represented as ordered sections with note events, string/fret targets, rhythm, tempo guidance, learning notes and prerequisite skill IDs. Do not invent the actual bass line in lesson copy. Record the local import/source metadata for the learner's own organisation. Do not add imported song assets to the public repository.

### F01 — Song structure and bass role

**Objective:** Understand the arrangement's sections and how the bass supports the music.

Teach:
- Section labels used by the locally imported or project-authored arrangement.
- Repetition and contrast between sections.
- Bass role: support pulse and harmony, connect sections and work with the drums.
- Explain the arrangement's simplifications honestly.

Exercises:
- Order the supplied arrangement sections.
- Match section labels to their role in the practice journey.
- Identify which previously learned skills are needed for the first phrase.

Mastery evidence:
- Correctly order the supplied sections and pass a song-structure knowledge check.

### F02 — Learn a first short section

**Objective:** Learn the first locally imported or project-authored short phrase without being overwhelmed.

Teach:
- Read the project's simple string/fret and rhythm display.
- Identify the target notes before playing.
- Break the phrase into smaller chunks.
- Set a comfortable slow tempo.

Exercises:
- Note-location preview on the virtual fretboard.
- Rhythm/count-in preview.
- Short phrase practice with repeat and reset controls.
- Self-check for relaxed hands and clean note changes.

Mastery evidence:
- Complete the guided phrase steps and note/fret quiz.
- Audio exercise report shows detected target-pitch matches and any uncertain/missed notes. Onset timing is shown only when calibrated. Do not infer exact fingering or technique.

### F03 — Learn remaining sections

**Objective:** Work through the other arrangement sections using the same structured method.

Teach:
- Reuse the learn → locate → count → practise → review cycle.
- Highlight new notes or rhythms only.
- Link new phrases to their prerequisite lessons.

Exercises:
- Section-by-section note-location activities.
- Rhythm breakdown.
- Phrase ordering and recall.
- Targeted revision links to the relevant skill modules.

Mastery evidence:
- Complete each imported or project-authored section's learning tasks and prerequisite checks.

### F04 — Transitions and larger blocks

**Objective:** Join adjacent song sections and practise the transition points.

Teach:
- Identify the final beat of one section and the start of the next.
- Practise the transition alone.
- Join two sections, then larger blocks.
- Use a slower tempo when needed.

Exercises:
- Order section blocks.
- Identify transition events.
- Practise section A → B using count-in and visual targets.
- Build up from two sections to a longer sequence.

Mastery evidence:
- Complete all transition-learning tasks and the guided section-joining sequence.

### F05 — Guided full-arrangement run-through

**Objective:** Complete the entire locally available beginner arrangement in sequence.

Teach:
- Prepare tuning, posture and practice tempo.
- Review section order.
- Use the guided timeline and metronome.
- Pause and revisit a section if needed.
- Review what felt difficult and choose next practice targets.

Exercises:
- Pre-run checklist.
- Guided full sequence with section markers.
- Learner confidence and difficulty review.
- Suggested next-practice plan.

Mastery evidence:
- App records completion of the full guided sequence and learner reflection.
- Audio report records confidence-qualified pitch matches and calibrated onset timing where available.
- Report physical technique as self-checked; do not claim exact fingering, note-duration quality or perfect performance.

## 8. Core interactive exercise types

Implement reusable exercise types rather than one-off screens for every lesson:

1. **Label and identify:** label instrument parts, strings, notation or fretboard positions.
2. **Order sequence:** arrange strings, note names, steps or song sections.
3. **Find on fretboard:** select the correct string/fret for a note.
4. **Name the note:** identify a note from a highlighted fretboard position.
5. **Compare and classify:** distinguish quarter/eighth notes, rests, intervals or articulation.
6. **Beat-grid tapping:** tap a visual rhythm against a metronome and score only the measured taps.
7. **Guided practice checklist:** walk through a physical task and record learner self-assessment.
8. **Phrase timeline:** show ordered note/fret targets and rhythmic spacing without scrolling tab-follow.
9. **Section joiner:** practise the order and transition between song sections.
10. **Reflection:** record confidence, perceived difficulty and learner-selected focus.

Every exercise must state whether its result is objectively measured, knowledge-checked or learner-reported.

## 9. Mastery and recommendation logic

- A lesson may be completed when its required instructional and interactive steps are done.
- A skill is mastered only when its defined gate has qualifying evidence.
- A self-check may be stored as learner-reported evidence but must not be treated as objective observation.
- Gates should normally require two qualifying attempts for objective app-measured tasks.
- If a gate depends on physical technique that Phase 1 cannot observe, the learner can complete a self-check, but the status must be labelled “self-checked” rather than “verified”.
- Recommendations should identify the specific skill to practise next, not merely repeat the whole module.
- A learner may access revision and optional enrichment regardless of gate status.

## 10. Content production and quality checklist

Before a lesson is marked ready:
- [ ] Learning objective is singular, specific and beginner-appropriate.
- [ ] Prerequisites are correct and do not create circular dependencies.
- [ ] Explanation uses defined terminology and plain language.
- [ ] Physical instruction is accurate and avoids unnecessary strain.
- [ ] Demonstration or visual is specified.
- [ ] At least one active learner interaction is included.
- [ ] Exercise instructions state exactly what to do.
- [ ] Common beginner errors have corrective hints.
- [ ] Mastery evidence is measurable or explicitly labelled self-reported.
- [ ] No unsupported claim of audio or visual assessment is made.
- [ ] Song import/source metadata is recorded and imported assets remain local.
- [ ] Lesson has been reviewed by a competent bass educator/player before production release.

## 11. Phase 1 acceptance criteria

1. Every module has lessons with objectives, prerequisites, activities, common errors and completion evidence.
2. Physical bass tasks are included throughout the fundamentals modules.
3. Self-assessment is visibly distinguished from app-measured results.
4. No feature claims to detect fretting technique, muting, posture or bass-playing accuracy in Phase 1.
5. Learner can practise open strings, fretting, coordination, string crossing, rhythm and fretboard knowledge with clear guidance.
6. Learner can complete the guided Live Forever beginner arrangement pathway using locally available or project-authored content.
7. Lesson content is data-driven and can be revised without changing exercise-rendering logic.

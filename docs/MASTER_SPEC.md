# Oasis Bass Coach — Phase 1 Master Specification

**Version:** 1.0.0  
**Status:** Approved implementation baseline — ready for Slice 00 handoff  
**Product:** Oasis Bass Coach  
**Practice engine:** OpenOasis Bass (internal module name; reusable engine)  
**Target learner:** Complete beginner  
**Target programme:** Intensive, mastery-based learning pathway  
**First song target:** Live Forever — beginner-adapted arrangement  
**Primary development platform:** Mac  
**Practice target:** Mac browser first; iPad Safari compatibility designed in from the start

## 1. Product outcome

Build a practical bass-learning application that takes a complete beginner from instrument setup through foundational technique, fretboard awareness and rhythm, then guides them through a complete beginner-adapted arrangement of their first Oasis song.

The product must teach skills, not merely display notes. It must provide structured instruction, deliberate practice, measured feedback and clear progression criteria.

### Phase 1 success definition

A learner can:

1. Connect a four-string bass through a supported USB audio interface.
2. Tune standard E-A-D-G tuning using the built-in tuner.
3. Identify the four strings and basic fretboard positions.
4. Learn and practise basic fretting-hand and plucking-hand technique using clear demonstrations and self-checks.
5. Play simple note sequences with audio feedback and practise rhythms with visual and metronome guidance.
6. Complete foundational exercises with feedback based only on evidence the app actually measures.
7. Learn a complete beginner-adapted Live Forever bass arrangement from locally available or user-provided content.
8. Play through the complete arrangement at a learner-selected tempo, receiving confidence-aware pitch feedback and calibrated onset-timing feedback where available.
9. Review an evidence-based learning report that separates verified knowledge, tuner results, audio-measured pitch/timing, self-checked technique and guided completion.

Phase 1 includes real-time monophonic note recognition for guided exercises and song phrases. It can report pitch matches, missed/incorrect/uncertain notes and onset timing where calibration is valid. It must not claim to verify physical technique, exact string/fret fingering, muting quality or note-duration accuracy.

There is no fixed 30-day deadline or day-by-day schedule. The programme is intensive by recommended practice workload, but progression is based entirely on demonstrated skill.

## 2. Product boundaries and deferred scope

### Included in Phase 1

- Responsive learning application.
- Data-driven, mastery-based curriculum organised into skill modules.
- Beginner lessons and exercises.
- Shared local audio capture and DSP foundation for tuner and exercise practice.
- Built-in chromatic bass tuner, including input selection, signal-level feedback and diagnostics.
- Monophonic bass note-event recognition for guided note-sequence and song-section exercises.
- Deterministic target-note matching, confidence-aware correct/incorrect/missed/uncertain feedback and calibrated onset-timing feedback.
- Four-string virtual fretboard.
- Metronome and simple timed exercises.
- Visual/metronome-led exercises that remain available without audio hardware.
- Audio-assisted note and phrase exercises using the connected bass input.
- Session completion, learning progress and local persistence.
- AI tutor with explicit limits on what it can claim.
- Optional Open Notebook knowledge integration.
- First-song learning module for Live Forever.
- Mac-first testing and iPad compatibility checks.

### Explicitly deferred to later phases

Do not implement these in Phase 1:

- PickHero-style scrolling tablature and automatic playhead following.
- Guitar Pro / GP import.
- Full MusicXML and MIDI song import pipeline.
- Advanced wait-until-correct-note mode.
- Automatic transcription of commercial recordings.
- Bass-stem isolation and source separation.
- AI-generated tablature.
- Large Oasis song catalogue.
- LED fretboard hardware.
- Native iPad application.
- Social, account, subscription or marketplace features.
- Full band rehearsal and ensemble features.

The architecture must not prevent these additions. Do not build abstractions or infrastructure solely for speculative future features.

## 3. Product structure

### Oasis Bass Coach

The learner-facing product:
- Dashboard and programme progress.
- Curriculum, lessons and exercises.
- Tuner and fretboard learning.
- Session review.
- AI tutor.
- First-song learning journey.

### OpenOasis Bass

A reusable internal practice-engine boundary:
- Audio capture and pitch events.
- Bass note and fretboard mapping.
- Metronome and exercise playback.
- Target-versus-played comparison.
- Session metrics.

In Phase 1 this is a set of modules/packages, not a separate application or independent service. It must not be coupled to Oasis song content.

## 4. Target learner and teaching approach

Assume no prior bass knowledge. Explain terminology when first introduced. Teach fundamentals before song material.

Training style:
- Intensive.
- Approximately 45–60 minutes per day.
- Active playing should occupy most of the session.
- Short explanations followed by demonstrations and exercises.
- Repetition and retrieval practice.
- Gradual reduction of visual assistance.
- Frequent low-pressure assessment.
- Clear feedback that distinguishes pitch, timing, duration and technique.

Do not overwhelm the learner with music theory before it is needed. Introduce concepts in the context of practical exercises.

## 5. Mastery-based curriculum

The detailed skill pathway, module outcomes, practice activities and acceptance criteria are maintained in [CURRICULUM.md](./CURRICULUM.md). Teaching content must follow the [Bass Teaching Quality Standard](./BASS_TEACHING_QUALITY_STANDARD.md). Exact Phase 1 gates are defined in [PROGRESSION_GATES.md](./PROGRESSION_GATES.md). The [visual learning specification](./VISUAL_LEARNING_SPEC.md), [exercise engine and mastery rules](./EXERCISE_ENGINE_SPEC.md), and [AI tutor behaviour specification](./AI_TUTOR_SPEC.md) define how lessons are presented, assessed and coached. That document is the content-design reference; this master specification defines the product-level constraints.

The curriculum is data-driven and editable. It is organised into skill modules rather than days or weeks. The suggested sequence below establishes dependencies, not deadlines:

| Module | Focus | Progression gate |
|---|---|---|
| 1. Instrument foundations | Bass parts, strings, tuning, posture, clean open notes and basic fretting | Identify strings, tune the instrument and produce clean open/fretted notes |
| 2. Playing technique | Alternating fingers, two-hand coordination, string crossing and muting | Play simple sequences across strings with control and minimal unwanted noise |
| 3. Rhythm and timing | Pulse, 4/4, quarter/eighth notes, rests and metronome | Maintain a steady pulse through simple patterns |
| 4. Fretboard and musical foundations | Note names, semitones, roots, fifths and octaves | Find basic notes and play simple root/fifth patterns |
| 5. Phrases and musical movement | Longer phrases, transitions, slides and introductory articulations | Play a short phrase consistently and connect its component parts |
| 6. Live Forever pathway | Beginner arrangement, sections, transitions and full run-through | Complete the whole beginner arrangement using the defined Phase 1 completion criteria |

Modules may overlap where useful. Introduce Live Forever in small, appropriate ways as soon as the learner has the prerequisites; do not hold all song material until the final module.

The curriculum engine must support:
- Skill modules and lessons organised by prerequisites, not calendar days.
- Learners spending as much time as needed on each skill.
- Lessons and exercises being repeated without penalty.
- Optional enrichment or review when a learner is ready.
- Revisiting earlier skills when later work exposes a weakness.
- Configurable mastery criteria and more than one qualifying attempt.
- Clear explanations of why a gate has or has not been passed.
- Suggested practice sessions and workload targets without deadlines or forced daily completion.

A gate should normally require at least two qualifying attempts, not one lucky result. The application must never label a learner late, behind schedule or incomplete because of elapsed calendar time.

## 6. Daily session template

Default target: 45–60 minutes.

| Activity | Duration |
|---|---:|
| Warm-up | 5 min |
| Technique | 10 min |
| Fretboard/music concept | 5–10 min |
| Rhythm/metronome | 10 min |
| Main practical exercise | 15–20 min |
| Review | 5 min |

The lesson system may adjust durations, but should preserve a balance of technique, rhythm, practical playing and review.

## 7. First-song requirements

Initial song target: **Live Forever**.

The Phase 1 song module teaches a beginner-adapted arrangement, divided into manageable sections. It must include:
- Song overview and learning objectives.
- Section-by-section practice.
- Notes, string/fret targets and rhythmic values.
- Tempo control and metronome.
- Repetition of individual phrases.
- Section transition exercises.
- Full-arrangement practice.
- Performance report and next steps.

This is a personal learning project, not a commercial song platform. Do not build a licensing, marketplace or rights-management subsystem. Support locally imported/user-provided arrangements and project-authored exercises. Keep imported commercial audio/tab files outside the public source repository by default (for example in a local content directory excluded by .gitignore); do not publish or redistribute them. Store song data separately from application code.

The first-song module must work with a simple exercise timeline. It does not require scrolling tablature, Guitar Pro parsing or automatic playhead following.

## 8. Audio and hardware assumptions

Initial physical setup:
- Four-string electric bass.
- Standard tuning E1, A1, D2, G2.
- USB audio interface, initially Behringer UMC202HD.
- Wired headphones.
- 6.35mm instrument cable.
- Mac USB adapter/hub supporting data.

The primary input is the audio interface, not the computer microphone. Allow device selection and clearly explain permissions.

Open-string reference frequencies:
- E1: 41.203 Hz
- A1: 55.000 Hz
- D2: 73.416 Hz
- G2: 97.999 Hz

Support configurable concert pitch reference, default A4=440 Hz. Do not infer the played string solely from pitch where the same pitch is available at multiple fretboard positions.

## 9. Phase 1 shared audio engine

The shared OpenOasis Bass audio engine requirements, event model, matching rules, calibration and test matrix are defined in [AUDIO_ENGINE_SPEC.md](./AUDIO_ENGINE_SPEC.md).

Phase 1 includes browser audio input selection, permission handling, signal-level diagnostics and local processing; confidence-qualified fundamental pitch estimation for the chromatic tuner; monophonic note-onset detection and note-event segmentation for guided practice; deterministic comparison of detected note events with target sequences; and correct, incorrect, missed, uncertain and conservatively classified extra/unmatched event feedback. Onset timing feedback is enabled only after the relevant browser/device latency calibration passes.

Tuner and practice modes share capture and pitch-estimation infrastructure but use separate presentation and interpretation paths. A stream of tuner pitch frames must never be mistaken for a stream of played note events.

## 10. Audio assessment boundaries

Phase 1 can assess pitch and onset timing when input quality, confidence and calibration requirements are satisfied. It cannot reliably identify the physical string/fret when the same pitch exists in multiple positions, the fingering used, hand posture, fretting pressure, muting technique or exact note duration.

Note-duration grading, advanced articulation/muting analysis, wait mode, polyphonic recognition, transcription and source separation remain later-phase capabilities. Low-confidence events must be reported as uncertain or unavailable, not incorrect.

## 11. Tuner requirements

Build a chromatic tuner with a bass-friendly default display:
- Detected note and octave.
- Frequency in Hz.
- Cents deviation.
- Sharp / flat / in-tune indication.
- Visual needle or equivalent.
- Standard E-A-D-G reference labels.
- Input device selection and input meter.
- Calibration reference.
- Clear guidance to pluck one open string at a time and allow it to ring.

Tuning correctness must be compared against a trusted reference tuner or calibrated tone source. Synthetic test tones are useful but do not replace physical validation.

## 12. Fretboard requirements

- Four strings in standard tuning.
- At least 12 frets visible, with layout adaptable to screen size.
- Correct note and octave mapping.
- String and fret labels.
- Highlight target note and detected pitch.
- Display note names and optionally scale degrees in lesson context.
- Support left-handed visual orientation later without changing note data.

Fretboard is a teaching visualisation, not a live LED hardware controller.

## 13. Exercise engine

Initial exercise types:
1. Open-string identification and playing.
2. Single-note fretting.
3. Alternating plucking fingers.
4. String changes.
5. Simple two-hand coordination.
6. Note identification/fretboard finding.
7. Quarter-note and eighth-note rhythm.
8. Metronome timing.
9. Root/fifth/octave patterns.
10. Short bass phrases.
11. Song-section phrases.

An exercise definition must be serialisable and data-driven. Include targets, timing, tempo, instructions, difficulty, success criteria and feedback hints.

The Phase 1 exercise renderer may use a simple staffless note sequence / tab-like row and fretboard highlight, with live target-versus-detected note feedback. It does not need a sophisticated scrolling tab interface or automatic playhead following.

## 14. Assessment and scoring

Phase 1 records learning and exercise completion, quiz results, metronome task outcomes, audio-derived note events and attempt history. Where confidence and calibration permit, it measures target notes versus detected pitches; correct, incorrect, missed, uncertain and conservatively classified extra/unmatched events; pitch confidence within an exercise; and onset timing error in milliseconds. Note-duration scoring remains deferred until event segmentation and note-off estimation are validated.

Report separate dimensions:
- Note accuracy.
- Timing consistency.
- Completion.
- Repeatability.

Do not collapse measures into a single opaque score. Phase 1 reports only metrics it can actually observe. Audio note accuracy must show its denominator and exclude uncertain events from definitive correct/incorrect totals. Timing is a separate metric and is unavailable until calibration passes.

Do not claim to measure finger technique, muting quality or hand posture from a mono audio signal. Those require separate observation or should be presented as self-check guidance.

## 14. AI tutor

The detailed behavioural contract is defined in [AI_TUTOR_SPEC.md](./AI_TUTOR_SPEC.md). The tutor must be candid and corrective when the learner is wrong; it must never offer false validation or claim evidence it does not have. It is a supportive instructor, not an agreeable cheerleader.

The tutor can:
- Explain beginner bass concepts.
- Explain lesson instructions and terminology.
- Answer learner questions.
- Explain measured learning results and Phase 1 audio exercise results supplied by the deterministic engine.
- Recommend the next exercise based on curriculum state and actual metrics.
- Help the learner understand the first song's structure and practice plan.

The tutor cannot:
- Claim it heard a note unless the audio engine provided a corresponding event.
- Invent timing or accuracy measurements.
- Claim visual technique assessment without visual evidence and an explicitly implemented vision feature.
- Replace deterministic scoring with an LLM guess.

Use a provider abstraction. Keep secrets server-side. Do not call an LLM for every note. Invoke it at question, lesson, or session-review boundaries.

## 15. Open Notebook

Use Open Notebook as the preferred optional knowledge base for Phase 1.

Create an "Oasis Bass Academy" notebook containing curated, source-attributed learning material:
- Bass fundamentals.
- Beginner technique.
- Rhythm and timing.
- Fretboard basics.
- Introductory music theory for bass.
- Practice and learning methods.
- Project-authored lesson material.
- User-provided and project-authored song-learning material.

Before integration, verify the current Open Notebook API, authentication, deployment and licence. Implement a small adapter behind an interface. The application must remain fully usable for core learning if Open Notebook is unavailable.

Do not store canonical learner progress solely in Open Notebook. Local application data is authoritative.

SurfSense is not part of the Phase 1 implementation. It may be reconsidered only if Open Notebook proves unsuitable.

## 16. Persistence and privacy

- Persist curriculum progress, exercise attempts, settings and session summaries locally.
- Use IndexedDB or an equivalent browser storage layer.
- Version persisted schemas and provide migrations.
- Do not upload audio by default.
- Do not store raw recordings unless the learner explicitly initiates a recording feature in a later phase.
- Clearly disclose any data sent to an external AI provider.
- Provide a reset/export path for learner progress if feasible within Phase 1.

## 17. User interface and screens

Initial screens:
1. Dashboard.
2. Curriculum / skill pathway.
3. Lesson.
4. Exercise.
5. Tuner.
6. Fretboard learning.
7. Live Forever song module.
8. Session/performance report.
9. Settings and audio diagnostics.

Design principles:
- Mac-first, responsive and iPad-friendly.
- Large, readable note and timing indicators.
- Minimal distraction during playing.
- Clear distinction between target and detected note.
- Useful empty, loading, error and permission states.
- Keyboard and touch interaction where relevant.
- No decorative controls without real behaviour.

## 18. Quality requirements

- Strict TypeScript.
- Automated unit and component tests.
- Browser-level smoke tests for important user journeys.
- Lint, typecheck and production build.
- Error handling and diagnostics.
- No secrets in client bundles.
- Imported personal song material is kept local and is not redistributed from the public source repository.
- No placeholder behaviour represented as finished.
- Accessibility basics: contrast, labels, keyboard navigation and readable text.
- Mac browser verification and iPad viewport checks.

Agents must smoke-test continuously during implementation and follow the repository's mandatory Superpowers verification workflow before completion. See [AGENT_RULES.md](../AGENT_RULES.md).

## 20. Phase 1 completion gate

Phase 1 is complete when:
- The app launches and retains progress.
- The built-in tuner works with real bass input and has been validated on all four open strings, including low E1.
- Beginner curriculum lessons and exercises are usable.
- Rhythm and metronome exercises provide meaningful feedback.
- Quiz, metronome and audio exercise feedback are based on results the application actually measures; uncertain events are not falsely scored.
- The learner can practise the complete personal-use Live Forever beginner arrangement with audio-assisted note feedback.
- A guided full run-through and evidence-based report show pitch and calibrated onset-timing results, while clearly identifying uncertain or unavailable measurements.
- Core learning remains available if AI or Open Notebook is offline.
- All acceptance tests and hardware checks are honestly reported.

## 21. Future phases

### Phase 2 — Advanced practice and performance analysis
Validated note-duration scoring, more advanced articulation and unwanted-noise analysis where technically reliable, PickHero-inspired scrolling tablature, playhead tracking, wait mode, tempo reduction, looping and richer import workflows.

### Phase 3 — Song intelligence
Local user-provided audio import, source separation research, candidate transcription, manual verification workflows and a growing personal song library.

### Phase 4 — Extended tutor and platforms
Voice tutor, richer knowledge workflows, advanced iPad experience and optional native integrations.

Future phases must extend the Phase 1 contracts where sensible. Do not implement them prematurely.

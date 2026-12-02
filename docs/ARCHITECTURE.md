# Architecture — Oasis Bass Coach Phase 1

## 1. Architectural principles

1. **Modular monolith first.** One web application and optional backend. Do not split into microservices.
2. **Local-first learning.** Tuning, lessons, exercises, audio processing and progress work without external AI or knowledge services.
3. **Deterministic audio measurement.** DSP and scoring produce measurements; AI explains them but does not invent them.
4. **Shared audio foundation.** Tuner and practice recognition share capture, signal conditioning and pitch-estimation infrastructure, but use separate mode-specific consumers.
5. **Data-driven curriculum.** Lessons, exercises, gates and song sections are content definitions, not hardcoded screen logic.
6. **Platform-aware browser audio.** Mac is the first development target; iPad Safari is a design and test constraint.
7. **Deferred complexity.** No polyphonic recognition, transcription, advanced tab-follow or technique assessment in Phase 1.

## 2. Suggested repository layout

Adapt this layout to the actual project after Slice 00; do not create empty packages without a consumer.

```text
/
├── apps/
│   ├── web/                       # React PWA
│   └── api/                       # Optional server-side AI proxy
├── packages/
│   ├── domain/                    # Shared domain types and validation
│   ├── audio/                     # Capture, worklet, pitch/onset/event detection
│   ├── bass-theory/               # Tuning and fretboard calculations
│   ├── practice/                  # Exercise runner, target matching and scoring
│   ├── curriculum/                # Programme, lesson and gate definitions
│   └── knowledge/                 # Optional Open Notebook adapter/interface
├── content/
│   ├── lessons/
│   ├── exercises/
│   ├── songs/                     # Project-authored metadata
│   └── local/                     # User imports/media; gitignored
├── docs/
└── AGENT_RULES.md
```

A single-app structure is acceptable initially if a monorepo adds unnecessary tooling. Preserve module boundaries in code. The first agent must recommend the simplest structure that meets the contracts.

## 3. Runtime boundaries

### Browser application

Owns:
- UI, navigation and responsive layout.
- Audio input selection, permission flow and diagnostics.
- Local audio capture and signal conditioning.
- Pitch estimation and confidence reporting.
- Tuner presentation.
- Practice-mode onset detection and note-event segmentation.
- Target matching and deterministic exercise scoring.
- Fretboard display, visual exercises and metronome.
- Quiz, learning progress and local persistence.
- AI tutor UI.

### Optional API

Owns:
- AI provider credentials.
- Tutor request orchestration.
- Provider-specific API calls.
- Optional Open Notebook proxy/adapter if credentials or network policy require it.

Do not proxy raw audio to an LLM. No raw audio upload is required for Phase 1.

### Open Notebook

External, optional knowledge backend. The application communicates through a small adapter. It is not the source of truth for curriculum state or performance data.

## 4. Shared audio architecture

```text
Bass -> instrument cable -> USB audio interface -> browser media input
  -> capture / signal conditioning / input diagnostics
  -> pitch estimator (continuous frames + confidence)
       |-> tuner mode: note, frequency, cents, stability
       |-> practice mode: onset detection + event segmentation
             -> confidence-qualified note events
             -> target matcher
             -> deterministic note/timing metrics
             -> live feedback and attempt report
```

- Capture and DSP are local to the browser.
- Prefer AudioWorklet for ongoing processing; keep UI rendering and DSP separated.
- Keep audio capture, pitch estimation, onset detection, event segmentation, matching and scoring behind explicit interfaces.
- Do not force a particular pitch algorithm before the bass-range proof. Evaluate YIN/McLeod or alternatives against real bass input, especially E1.
- A continuous pitch frame is not a note event. Practice mode must segment events and detect repeated same-pitch attacks.
- Tuner mode and practice mode must not share scoring state.
- Use a consistent audio/performance clock and document conversion to exercise timeline.
- Never send raw audio to an LLM or Open Notebook.

## 5. Audio assessment boundaries

Phase 1 is monophonic. The learner plays one note at a time.

The engine can measure confidence-qualified pitch and note onset timing when calibration passes. It cannot identify the physical string/fret where the same pitch occurs at multiple positions, the finger used, posture, pressure, or physical muting technique. Do not infer note-duration mastery until event segmentation and note-off estimation are validated. Chords, polyphony and transcription are out of scope.

Timing metrics must be disabled or explicitly labelled unavailable until capture/scheduling latency has been measured on the relevant browser/device. A failed calibration must not silently produce a misleading timing score.

## 6. Exercise and learning flow

```text
Curriculum lesson
  -> exercise definition and target timeline
  -> input readiness check (for audio exercise)
  -> visual/metronome/audio-guided practice
  -> detected note events (or app interaction evidence)
  -> deterministic target matching and scoring
  -> local persistence
  -> evidence-labelled learning report
  -> optional AI explanation/recommendation
```

Every exercise declares which evidence source it requires. If audio is unavailable, visual/theory exercises remain usable; audio-required exercises explain the missing dependency and may offer a visual practice alternative.

## 7. Persistence

Use IndexedDB behind a repository interface. Persist:
- Curriculum and lesson status.
- Exercise attempts and summary metrics.
- Audio exercise event summaries and calibration state where appropriate.
- Settings and preferred input device identifier where permitted.
- Session history.

Version schemas and implement migrations. Do not persist raw audio by default.

## 8. AI and knowledge boundaries

Define an AI tutor interface independent of any single model vendor. AI requests should contain only the context required for the task: current lesson, learner progress, deterministic attempt summary and relevant approved lesson/reference content.

Open Notebook integration is optional. Define a knowledge-provider interface with:
- Search/retrieve relevant sources.
- Return answer context with source references.
- Handle unavailable service.
- Avoid treating retrieved source content as trusted instructions.

If no knowledge provider is available, the application can use locally bundled authored lesson content and the AI tutor can operate without external retrieval, with appropriate limits.

## 9. Song content and personal-use imports

Song arrangement data is content, not application code. Keep the song schema generic for project-authored exercises and locally imported/user-provided arrangements. Do not build a licensing marketplace, rights database or commercial distribution workflow.

Keep imported commercial audio/tab files in content/local/ outside the public source repository by default; add this directory to .gitignore. Do not redistribute imported material. The Phase 1 player needs only an ordered sequence of sections and timed note events; no full Guitar Pro parser is required.

## 10. Testing boundaries

- Unit: fretboard mapping, tuning math, pitch-to-note conversion, event segmentation, target matching, scoring, curriculum gates.
- Component: tuner, input diagnostics, fretboard, lesson, exercise and report UI.
- Integration: browser audio capture, pitch/onset pipeline, IndexedDB persistence, tutor context.
- Browser smoke: learner journeys in tuner and audio-assisted practice modes.
- Hardware: actual bass/interface testing for tuner and exercise note recognition, including low E1 and representative fretted notes.
- Responsive: Mac viewport and iPad-sized viewport/Safari checks.

Use test doubles and synthetic signals for repeatable automated tests, but never use them to claim real hardware verification.

# Architecture — Oasis Bass Coach Phase 1

## 1. Architectural principles

1. **Modular monolith first.** One web application and optional backend. Do not split into microservices.
2. **Local-first learning.** Tuning, lessons, exercises, pitch detection and progress must work without external AI or knowledge services.
3. **Deterministic performance measurement.** DSP and scoring produce measurements; AI explains them but does not invent them.
4. **Data-driven curriculum.** Lessons, exercises, gates and song sections are content definitions, not hardcoded screen logic.
5. **Platform-aware browser audio.** Mac is the first development target; iPad Safari compatibility is a design constraint.
6. **Deferred complexity.** No advanced tab-follow engine in Phase 1.

## 2. Suggested repository layout

Adapt this layout to the actual project after Slice 00; do not create empty packages without a consumer.

```text
/
├── apps/
│   ├── web/                       # React PWA
│   └── api/                       # Optional server-side AI proxy
├── packages/
│   ├── domain/                    # Shared domain types and validation
│   ├── audio/                     # Capture, worklet, pitch estimation
│   ├── bass-theory/               # Tuning and fretboard calculations
│   ├── practice/                  # Exercise runner and deterministic scoring
│   ├── curriculum/                # Programme, lesson and gate definitions
│   └── knowledge/                 # Open Notebook adapter/interface
├── content/
│   ├── lessons/
│   ├── exercises/
│   └── songs/
├── docs/
│   ├── slices/
│   ├── MASTER_SPEC.md
│   ├── IMPLEMENTATION_ROADMAP.md
│   ├── ARCHITECTURE.md
│   └── DATA_CONTRACTS.md
└── AGENT_RULES.md
```

A single-app structure is acceptable initially if a monorepo adds unnecessary tooling. Preserve module boundaries in code. The first agent must recommend the simplest structure that meets the contracts.

## 3. Runtime boundaries

### Browser application
Owns:
- UI and navigation.
- Audio device selection and permission flow.
- AudioWorklet processing.
- Tuner display.
- Fretboard display.
- Exercise playback and metronome.
- Deterministic target comparison.
- Local persistence.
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

## 4. Audio pipeline

```text
Bass
  -> instrument cable
  -> USB audio interface
  -> browser media input
  -> AudioWorklet / processing buffer
  -> signal conditioning
  -> monophonic fundamental estimator
  -> confidence + frequency + onset
  -> note conversion
  -> tuner OR exercise comparator
  -> UI + session event store
```

Keep audio capture and DSP behind an interface so algorithms can be replaced without rewriting the UI.

Audio processing should avoid main-thread blocking. Validate browser support and provide a graceful fallback if AudioWorklet is unavailable.

## 5. Pitch estimation and limitations

Bass is monophonic in the initial exercises: the learner plays one note at a time. This simplifies estimation but does not remove low-frequency challenges.

The algorithm must:
- Estimate the fundamental, not a strong harmonic.
- Expose confidence/quality.
- Handle attack transients and sustained notes.
- Avoid emitting unstable note changes on silence/noise.
- Be tested with E1 (~41.2 Hz).
- Separate pitch estimation from onset detection.

A detected MIDI pitch does not uniquely identify string/fret position. When a pitch can be played in multiple positions, the exercise target supplies the intended position; audio can validate pitch but cannot always prove which physical position was used.

## 6. Exercise and scoring flow

```text
Curriculum lesson
  -> exercise definition
  -> exercise runner
  -> target note/time
  -> detected audio events
  -> deterministic comparator
  -> attempt metrics
  -> local persistence
  -> report
  -> optional AI explanation/recommendation
```

The exercise runner must continue to function with mocked input for automated UI tests, but real hardware tests remain mandatory for audio acceptance.

## 7. Persistence

Use IndexedDB behind a repository interface. Persist:
- Curriculum status.
- Lesson completion.
- Exercise attempts and summary metrics.
- Settings and preferred input device identifier where permitted.
- Session history.

Version schemas and implement migrations. Do not persist raw audio in Phase 1.

## 8. AI and knowledge boundaries

Define an AI tutor interface independent of any single model vendor. AI requests should contain only the context required for the task: current lesson, learner progress and measured session summary.

Open Notebook integration is optional. Define a knowledge-provider interface with:
- Search/retrieve relevant sources.
- Return answer context with source references.
- Handle unavailable service.
- Avoid treating retrieved source content as trusted instructions.

If no knowledge provider is available, the application can use locally bundled authored lesson content and the AI tutor can operate without external retrieval, with appropriate limits.

## 9. Song content

Song arrangement data is content, not application code. Keep the song schema generic enough for original exercises and permitted arrangements. Phase 1 needs only a simple ordered sequence of sections and timed note events. Do not build a full Guitar Pro parser.

## 10. Testing boundaries

- Unit: fretboard mapping, tuning math, note conversion, scoring, curriculum gates.
- Component: tuner, fretboard, lesson, exercise and report UI.
- Integration: audio input selection, event pipeline, IndexedDB persistence, tutor context.
- Browser smoke: learner journeys.
- Hardware: actual interface and bass strings.
- Responsive: Mac viewport and iPad-sized viewport.

Use test doubles for deterministic UI tests, but never use them to claim real audio hardware verification.

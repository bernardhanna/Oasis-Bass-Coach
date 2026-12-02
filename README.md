# Oasis Bass Coach

A structured, AI-assisted bass-learning application designed to take a complete beginner through bass fundamentals and into their first Oasis song.

## Phase 1 goal

Teach a complete beginner to tune a four-string bass, learn foundational technique and rhythm, practise with visual and metronome guidance, and work towards a complete beginner-adapted arrangement of **Live Forever**.

The curriculum is an intensive, mastery-based learning pathway. It has no fixed 30-day deadline or calendar-based unlocks. Learners progress when they demonstrate the required skills, and can spend as long as needed on difficult concepts.

## Product boundaries

- **Oasis Bass Coach:** curriculum, lessons, exercises, progression, AI tutor and progress tracking.
- **OpenOasis Bass:** shared local audio, fretboard, note-event matching and reusable practice engine; advanced tab-following remains a future capability.

Phase 1 includes a shared local audio engine for the built-in tuner and monophonic note recognition in guided exercises. It can compare detected pitches with targets and report calibrated onset timing. It does not assess physical technique, exact fingering, note duration or muting. PickHero-style scrolling tablature and automated transcription remain deferred.

## Development workflow

All agents must follow [AGENT_RULES.md](AGENT_RULES.md). In particular:
- Smoke-test continuously as features are built.
- Use Superpowers verification-before-completion workflow where available.
- Run final checks after the last code change.
- Commit small, verified increments regularly to this repository.
- Never claim a test or hardware check passed unless it was actually run.

## Initial technical direction

- React, TypeScript, Vite and Tailwind.
- Web Audio API and AudioWorklet for shared tuner and practice audio processing.
- IndexedDB for local progress.
- Backend-mediated AI integrations.
- Open Notebook as an optional knowledge backend, not a runtime dependency for core learning.

Start with [the master specification](docs/MASTER_SPEC.md), [the mastery-based curriculum](docs/CURRICULUM.md), [the detailed lesson catalogue](docs/LESSON_CATALOG.md), [the learning experience](docs/LEARNING_EXPERIENCE.md), [visual learning and practice UI](docs/VISUAL_LEARNING_SPEC.md), [exercise engine and mastery rules](docs/EXERCISE_ENGINE_SPEC.md), [AI tutor behaviour](docs/AI_TUTOR_SPEC.md), [the architecture](docs/ARCHITECTURE.md), [the data contracts](docs/DATA_CONTRACTS.md) and [progression gates](docs/PROGRESSION_GATES.md), [the bass teaching quality standard](docs/BASS_TEACHING_QUALITY_STANDARD.md), [audio engine specification](docs/AUDIO_ENGINE_SPEC.md), [the implementation roadmap](docs/IMPLEMENTATION_ROADMAP.md) and [agent handoff](docs/AGENT_HANDOFF.md).

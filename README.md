# Oasis Bass Coach

A structured, AI-assisted bass-learning application designed to take a complete beginner through bass fundamentals and into their first Oasis song.

## Phase 1 goal

Teach a complete beginner to tune a four-string bass, learn foundational technique and rhythm, practise with measured feedback, and play a complete beginner-adapted arrangement of **Live Forever**.

The initial programme is a 30-day intensive curriculum. Progression is mastery-based: the calendar is a target, not a substitute for demonstrated ability.

## Product boundaries

- **Oasis Bass Coach:** curriculum, lessons, exercises, progression, AI tutor and progress tracking.
- **OpenOasis Bass (future practice engine):** reusable audio detection, fretboard, practice scoring and eventually advanced tab-following capabilities.

Phase 1 focuses on the foundations and first song. Advanced PickHero-style scrolling tablature, automated transcription and other advanced features are deliberately deferred.

## Development workflow

All agents must follow [AGENT_RULES.md](AGENT_RULES.md). In particular:
- Smoke-test continuously as features are built.
- Use Superpowers verification-before-completion workflow where available.
- Run final checks after the last code change.
- Commit small, verified increments regularly to this repository.
- Never claim a test or hardware check passed unless it was actually run.

## Initial technical direction

- React, TypeScript, Vite and Tailwind.
- Web Audio API and AudioWorklet for local audio processing.
- IndexedDB for local progress.
- Backend-mediated AI integrations.
- Open Notebook as an optional knowledge backend, not a runtime dependency for core learning.

See the project specifications and implementation slice briefs in `docs/` as they are added.

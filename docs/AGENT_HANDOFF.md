# Cursor Agent Handoff — Oasis Bass Coach Phase 1

**Repository:** https://github.com/bernardhanna/Oasis-Bass-Coach  
**Canonical branch:** main  
**Product baseline:** [Master Specification](./MASTER_SPEC.md)  
**Delivery sequence:** [Implementation Roadmap](./IMPLEMENTATION_ROADMAP.md)  
**Agent rules:** [AGENT_RULES.md](../AGENT_RULES.md)

## 1. Handoff status

The project is ready for implementation of Phase 1, beginning with Slice 00 (repository and app foundation).

The repository currently contains specifications and planning documents. Before assuming an application already exists, inspect the actual repository tree and git history. Do not invent an existing implementation or overwrite files blindly.

The agreed Phase 1 scope includes:
- React + TypeScript + Vite + Tailwind responsive PWA, Mac first and iPad Safari-compatible.
- Shared local audio capture and DSP foundation.
- Built-in chromatic tuner for standard E-A-D-G tuning.
- Monophonic note-event recognition during guided exercises and song phrases.
- Deterministic target-pitch matching and confidence-aware exercise reports.
- Calibrated onset-timing feedback only where device/browser calibration passes.
- Data-driven mastery-based curriculum, lessons, exercises, fretboard, metronome and AI tutor.
- Personal-use Live Forever learning pathway using locally available/user-provided arrangement content.
- Local persistence and AI-independent core learning.

Phase 1 does not include polyphonic recognition, transcription, source separation, note-duration grading, reliable muting/technique assessment, exact physical string/fret/finger verification or advanced PickHero-style tab following.

## 2. Non-negotiable product decisions

1. Mastery-based progression. No numbered days, countdowns, streaks, overdue states or missed-day penalties.
2. The learner is a complete beginner. Explain terms and teach concepts progressively.
3. The AI tutor must be honest, corrective and evidence-grounded. It cannot change scores or mastery.
4. DSP and deterministic application logic own all audio measurements. The AI never invents them.
5. Audio note detection is Phase 1, not a future bolt-on. Tuner and practice mode share capture and pitch-estimation foundations.
6. Audio practice is monophonic: one bass note at a time.
7. A detected pitch does not prove which physical string/fret/finger was used where the same pitch exists in multiple positions.
8. Timing results are unavailable until the relevant browser/device latency calibration passes.
9. Physical technique, posture, muting and exact note-duration quality are not verified in Phase 1.
10. Visual/theory learning must remain usable without a bass or audio interface.
11. External bass-player review is welcome but is not a release blocker. Follow the Bass Teaching Quality Standard.
12. This is a personal-use project. Do not build a commercial licensing or song marketplace subsystem. Keep imported commercial audio/tab files local and out of the public source repository by default; do not redistribute them.

## 3. Read these documents before implementation

Required:
- [README](../README.md)
- [Agent rules](../AGENT_RULES.md)
- [Master specification](./MASTER_SPEC.md)
- [Architecture](./ARCHITECTURE.md)
- [Data contracts](./DATA_CONTRACTS.md)
- [Implementation roadmap](./IMPLEMENTATION_ROADMAP.md)
- [Audio engine specification](./AUDIO_ENGINE_SPEC.md)
- [Exercise engine](./EXERCISE_ENGINE_SPEC.md)
- [Progression gates](./PROGRESSION_GATES.md)
- [AI tutor](./AI_TUTOR_SPEC.md)
- [Bass teaching quality standard](./BASS_TEACHING_QUALITY_STANDARD.md)

Also read the relevant curriculum, lesson catalogue, visual learning and learning experience documents before changing those areas.

If documents conflict, stop and report the conflict. Do not silently choose one.

## 4. Initial work allocation

### Agent A — Foundation and application shell (start immediately)

Own:
- Slice 00: repository and app foundation.
- Slice 01: responsive application shell, after Slice 00 is verified.

First actions:
1. Inspect repository tree, current branch, git status and existing code.
2. Identify whether any app scaffold exists. Preserve useful work.
3. Recommend the simplest project structure that respects the architecture boundaries; avoid creating empty packages or unnecessary monorepo tooling.
4. Scaffold React, TypeScript, Vite and Tailwind if no suitable app exists.
5. Configure scripts for dev, build, lint, typecheck and automated tests.
6. Add or update .gitignore so local imports under content/local/ and environment secrets are never committed.
7. Add a minimal browser smoke-test path.
8. Build a responsive app shell with navigation placeholders for Dashboard, Learn, Practice, Tuner and Settings. Placeholders must be clearly labelled as not yet implemented; do not imply features work.
9. Run the app and smoke-test the initial route at a Mac viewport and an iPad-sized viewport.
10. Commit small verified increments to the canonical repository and report exact evidence.

Do not implement the audio DSP, curriculum or AI tutor in this slice.

### Agent B — Audio feasibility research (after foundation exists)

Initially research/prototype only; do not independently invent or modify shared contracts.

Own:
- Slice 02: shared audio capture and diagnostics.
- Slice 03: pitch/onset feasibility proof, after agreeing interfaces with Agent A.

Investigate browser support, AudioWorklet constraints, low-E1 pitch estimation, harmonic errors, onset segmentation and timing calibration. Compare candidate algorithms using measured tests. Keep tuner frames separate from note events.

If no physical bass/interface is available, develop synthetic test fixtures and mark real hardware validation BLOCKED/NOT RUN. Do not claim real-bass accuracy.

### Agent C — Learning content (can work in parallel in isolated content files)

Own:
- Detailed Module A teaching content for lessons A01–A05.
- Follow the curriculum, lesson catalogue and Bass Teaching Quality Standard.
- Include beginner-friendly explanations, demonstrations, practice instructions, common mistakes, troubleshooting, self-checks, quiz answers and tutor guidance.
- Check every tuning, note, fret and interval example.
- Do not change runtime contracts, architecture or progression code.
- Record reliable source notes for material technical claims; document uncertainty rather than guessing.

### Later workstreams

- Fretboard domain model and visualisation can begin once the shared domain contract is agreed.
- Do not run agents concurrently against the same files or shared contracts.
- Integrate isolated branches/worktrees through review and verification.

## 5. First task prompt for Cursor

Use this as the initial Agent A task:

> Read AGENT_RULES.md, README.md, docs/MASTER_SPEC.md, docs/ARCHITECTURE.md, docs/DATA_CONTRACTS.md and docs/IMPLEMENTATION_ROADMAP.md before changing anything.
>
> Implement **Slice 00 — Repository and App Foundation only**.
>
> First inspect the actual repository, branch, git status and existing files. Preserve any existing implementation. If no suitable app exists, scaffold the smallest maintainable React + TypeScript + Vite + Tailwind application. Configure working dev, production build, lint, typecheck and automated test commands. Add a minimal browser smoke test and prove the app boots and its initial route works.
>
> Do not implement tuner, audio DSP, note recognition, curriculum, lesson content, AI or song features in this slice. Do not create speculative empty packages. Follow the repository's commit policy: smoke-test continuously, invoke Superpowers verification-before-completion before claiming completion, inspect the diff and commit only verified increments.
>
> Finish with the exact completion report format from AGENT_RULES.md, including commands, outcomes, smoke-test evidence, limitations and commit SHA. If Superpowers verification or browser/hardware checks are unavailable, mark them BLOCKED/NOT RUN honestly.

## 6. Required implementation loop

For every slice:
1. Inspect current state and relevant contracts.
2. State the smallest planned change and acceptance criteria.
3. Implement a vertical increment.
4. Run targeted automated tests.
5. Launch the app and smoke-test the affected real user flow.
6. Run lint, typecheck and production build where configured.
7. Inspect final diff and check for unintended changes.
8. Invoke Superpowers verification-before-completion.
9. Commit verified increments to the canonical repository.
10. Report exact evidence and remaining blockers.

A green build alone is not proof that the learner-facing feature works. Never fabricate test results, screenshots, hardware evidence or verification.

## 7. Definition of Phase 1 audio success

A learner can connect a bass through an audio interface, tune all four open strings, launch an audio-assisted exercise, play a monophonic note sequence and receive confidence-aware feedback about detected pitches. The app can show onset timing only after calibration passes. It clearly distinguishes measured audio evidence from self-checked physical technique.

The engine must be tested with actual bass/interface input, including E1 and representative fretted notes, before real-hardware acceptance is claimed.

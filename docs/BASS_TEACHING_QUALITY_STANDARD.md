# Bass Teaching Quality Standard

**Applies to:** All Phase 1 lesson content, demonstrations, exercise instructions, feedback and AI tutor knowledge.
**Purpose:** Maintain careful, consistent beginner instruction without making external expert review a prerequisite for development or release.

## 1. Evidence and source discipline

- Prefer established, reputable bass-instruction and music-education sources for technical claims.
- Cross-check claims that materially affect technique, safety, tuning, fretboard mapping or musical correctness against more than one reliable reference where practical.
- Keep a source note for non-obvious technical claims in the lesson authoring record. Do not invent citations or imply a source says more than it does.
- Distinguish established facts, common teaching conventions, optional approaches and project-specific simplifications.
- When reliable sources disagree or the correct advice depends on the player, explain the variation rather than presenting one approach as universal.
- Do not use an LLM-generated answer as its own evidence.

## 2. Beginner-first instruction

- Assume the learner has never held a bass. Define terminology at first use.
- Teach one new physical or theoretical concept at a time.
- Explain the purpose of an action before asking the learner to repeat it.
- Demonstrate, give a short guided attempt, identify common problems, then provide a manageable retry.
- Introduce speed only after the learner understands the movement and can attempt it comfortably.
- Offer shorter alternatives and learner-selected tempos. Never force practice through pain, numbness or persistent strain.

## 3. Physical technique: cautious and non-prescriptive

- Do not describe a single hand position, thumb anchor, plucking location, strap height or posture as mandatory for every player.
- Explain a safe, practical starting option and identify reasonable alternatives where relevant.
- Avoid rigid rules such as one-finger-per-fret as a universal requirement.
- Encourage relaxed movement and the minimum pressure needed for a clear note, without prescribing force.
- Explain that instrument size, anatomy, comfort, musical context and teacher preference can affect technique.
- Where an instruction is uncertain or individual-specific, label it as a starting suggestion and encourage the learner to stop if it causes discomfort.
- Never claim the app has observed or verified physical technique in Phase 1.

## 4. Accuracy checks for authored content

Before lesson content is accepted, check:
- Standard tuning and string order are correct: low to high E1, A1, D2, G2.
- Note names, octaves, semitones, intervals and string/fret examples are calculated correctly.
- Fretboard diagrams agree with the canonical note-mapping implementation.
- Rhythm examples add up correctly and align with their written count/grid.
- Exercise instructions, targets, answer keys, hints and progression-gate criteria agree.
- Demonstrations do not contradict the written instruction.
- Physical practice is labelled self-checked unless an implemented sensor genuinely measures it.
- Song material has documented permitted provenance and is not copied from unlicensed tablature or recordings.

## 5. Required lesson structure

Each practical lesson should include, where applicable:
1. Learning outcome in plain language.
2. Short explanation of the concept and relevant terminology.
3. Clear setup and instrument requirements.
4. Step-by-step demonstration/instruction.
5. A short, low-pressure guided exercise.
6. Common mistakes and likely causes.
7. One practical correction or troubleshooting step at a time.
8. A self-check that does not pretend to be sensor assessment.
9. A short knowledge check or retrieval prompt.
10. Clear completion evidence and next step.

## 6. AI tutor constraints

- The tutor must ground explanations in approved lesson/reference content and actual application state.
- It must correct errors directly and explain uncertainty.
- It must not invent technique rules, measurements, progress or evidence.
- It must not validate a physical movement it cannot observe.
- It must distinguish verified knowledge, tuner measurements, learner self-checks and guided completion.
- It must not override deterministic assessment or progression gates.

## 7. Agent content-review checklist

Before committing a lesson or changing teaching content, the agent must:
- [ ] Check the relevant lesson against this standard.
- [ ] Verify factual note/fret/interval and rhythm examples independently.
- [ ] Check consistency with the curriculum, lesson catalogue, exercise contracts and progression gates.
- [ ] Review the wording for absolute or overconfident physical-technique claims.
- [ ] Add or update source notes for material technical claims.
- [ ] Add/update content tests where facts or answer keys are machine-checkable.
- [ ] Report any unresolved uncertainty rather than silently guessing.

External bass-player feedback is welcome when available, but is not a mandatory dependency or release blocker. This standard reduces avoidable risk; it does not claim that every teaching choice has been professionally certified.

# Learning Experience Specification — Oasis Bass Coach Phase 1

**Status:** Proposed  
**Applies to:** Phase 1 learner experience  
**Parent:** [Master Specification](./MASTER_SPEC.md)  
**Curriculum:** [Mastery-Based Curriculum](./CURRICULUM.md)

## 1. Learning model

The application combines five modes. A learner should move between them naturally within a lesson rather than being left with a list of unrelated exercises.

1. **Teach:** concise explanation of one concept, why it matters and what to do physically.
2. **Understand:** interactive question, note-identification task or fretboard activity.
3. **Practise:** guided repetition with a clear target, tempo and success condition.
4. **Apply:** use the skill in a musical phrase or the current song section.
5. **Review:** summarise what was completed, what was difficult and what to practise next.

The default lesson sequence is Teach → Understand → Practise → Apply → Review. A lesson may omit a mode when it is not pedagogically useful, but should not consist only of passive reading.

## 2. Lesson design

Every lesson definition should include:
- Title, skill module and prerequisite lesson/skill IDs.
- Prerequisite skills.
- One primary learning objective.
- Estimated duration.
- Plain-language explanation.
- Key terms with beginner-friendly definitions.
- Physical setup / instrument instructions where relevant.
- One or more demonstrations (text, diagram, animation or audio where available).
- Interactive knowledge check.
- Practical exercise references.
- Common beginner mistakes and corrective hints.
- Completion criteria.
- Optional extension / repeat practice.

Keep each teaching segment short. Introduce one new core idea at a time. Avoid unexplained jargon and explain notation before expecting the learner to use it.

## 3. Interaction patterns

### Teach cards
- One concept per card.
- Short explanation and clear action.
- Optional "show me" visual.
- Learner can replay or revisit the explanation.

### Fretboard activities
- Ask the learner to find a named note or fret.
- Highlight a string/fret target after an attempt or when help is requested.
- Show note names and octave.
- Explain the relationship between adjacent frets (semitones).
- When practice audio is active, show the detected pitch and whether it matches the target. Do not imply that pitch detection proves the learner used the displayed physical string/fret when the same pitch exists elsewhere.

### Rhythm activities
- Count-in and visible beat indicator.
- Configurable slow practice tempo.
- Quarter notes, eighth notes and rests introduced progressively.
- Learner taps or follows the visual/metronome pattern in Phase 1.
- Be explicit that visual/tap results are not a measurement of bass playing accuracy.

### Knowledge checks
- Multiple choice, note matching, ordering and simple recall.
- Immediate explanation after an answer.
- Allow retry.
- Track attempts and concepts needing revision.
- Avoid trick questions.

### Practice tasks
- State exactly what to play, how to position hands and how many repetitions to attempt.
- Provide a target tempo and a slower option.
- Offer a self-check checklist for technique that cannot be measured by the app.
- In Phase 1, combine visual targets and metronome guidance with audio note recognition where the learner has connected a supported input. Report pitch matches and calibrated onset timing only; keep physical technique self-checked.

## 4. Learner journey and practice planning

The dashboard should show:
- Current skill module and mastery status.
- Next recommended lesson or exercise.
- Progress by skill area and through the overall learning pathway.
- Recently practised skills and skills due for review.
- A simple reminder of the current focus.
- Quick access to tuner and resume practice.

There is no fixed day number, countdown or completion deadline. A suggested intensive practice session is approximately 45–60 minutes:
1. Warm-up — about 5 minutes.
2. Technique lesson and practice — about 10 minutes.
3. Fretboard concept — about 5–10 minutes.
4. Rhythm / metronome — about 10 minutes.
5. Main phrase or song application — about 15–20 minutes.
6. Review — about 5 minutes.

The learner may pause and resume at any point. Do not penalise missed days, show overdue states or force calendar progression. The learner may complete multiple modules in one session or spend many sessions on one skill.

## 5. Progression and mastery

The curriculum is a pathway, not a 30-day challenge. Suggested practice durations are guidance only; no learner is expected to complete a module within a day or week.

Progress should be skill-based, not simply time-based.

Track:
- Skill/module status and prerequisite completion.
- Lesson viewed/completed.
- Knowledge-check outcomes.
- Exercise completion.
- Metronome/tap task outcomes where applicable.
- Repetition count.
- Self-reported confidence, clearly labelled as self-reported.
- Gate status and reasons.

A progression gate:
- Lists its prerequisite skill, lesson and exercise IDs.
- States the pass criteria before the attempt.
- Requires repeatable success (normally at least two qualifying attempts).
- Explains which skill needs more work when not passed.
- Allows review and retry without penalty.
- Is independent of elapsed time, session count or calendar date.

Do not use a single opaque "bass skill" score. Show progress by skill area: instrument familiarity, fretboard, technique knowledge, rhythm and song readiness.

## 6. AI coach behaviour

The AI tutor is a technically accurate, demanding and supportive bass instructor. It must prioritise learning correctness over reassurance. It should correct wrong answers clearly, explain why they are wrong and give a practical retry. It must not tell the learner they are doing something correctly merely to be encouraging.

It may:
- Re-explain a lesson in simpler terms.
- Give another example.
- Explain why a quiz or fretboard answer was wrong.
- Identify a specific correct answer when deterministic app evidence supports it.
- Suggest a short revision activity.
- Help plan a practice session.
- Explain music theory in the context of the current bass lesson.
- Interpret actual saved progress and measured quiz/metronome results.
- Help the learner break a song section into manageable chunks.

It must:
- Know the current lesson and learner progress supplied by the app.
- Distinguish deterministic app evidence, verified lesson/reference content, learner self-report and tutor inference.
- Correct known incorrect answers directly; never agree just to be encouraging.
- Never claim it heard the bass in Phase 1.
- Never grade note accuracy, muting, fretting pressure, hand posture or bass-playing timing from audio in Phase 1.
- Never say physical technique is correct unless a real implemented assessment feature supplies that evidence.
- Never invent metrics or override exercise results, mastery gates or progression state.
- Give one practical correction at a time and explain uncertainty.
- Encourage slower, controlled repetition when the learner is struggling.

The tutor should use a correction sequence when appropriate: state what is wrong or unknown, explain why, give one change to make, then offer a short retry. Praise must be specific and evidence-based. "You selected the correct fret on both attempts" is acceptable when the app recorded that. "Your playing sounds perfect" is not acceptable without audio assessment.

AI must be optional. All core lessons, exercises, tuner functions and progress tracking remain usable without it. See [AI_TUTOR_SPEC.md](./AI_TUTOR_SPEC.md) for the full behavioural and evaluation contract.

## 7. First-song learning journey

The Live Forever module should use a staged approach:
1. Explain the song-learning goal and required skills.
2. Introduce the beginner arrangement and its structure.
3. Teach one short section at a time.
4. Practise the notes and rhythm in each section using the visual guide and metronome.
5. Repeat difficult phrases at a reduced tempo.
6. Practise transitions between adjacent sections.
7. Join sections into larger blocks.
8. Complete a full guided run-through.
9. Review completion and identify sections to revisit.

The app must clearly label the arrangement as beginner-adapted. This is a personal-use project: support local user-provided/imported song material and project-authored content without building a licensing or marketplace subsystem. Keep imported commercial audio/tab files out of the public source repository and do not redistribute them.

Phase 1 completion includes an audio-assisted full-arrangement run where supported, with separate pitch and calibrated onset-timing results. It must not claim verified physical technique, exact fingering or note-duration quality.

## 8. Accessibility and usability

- Responsive layout for Mac and iPad-sized screens.
- Large tap targets for practice controls.
- Clear typography and high contrast.
- Keyboard-operable controls.
- Avoid relying on colour alone to communicate correctness.
- Provide text labels for visual indicators.
- Allow instructions to be revisited without losing exercise progress.
- Keep the active practice view visually calm and uncluttered.

## 9. Acceptance tests

1. A new learner can understand what to do next from the dashboard.
2. The curriculum has no fixed day sequence, countdown or overdue state.
3. A lesson explains a single concept and includes an active learning task.
4. A learner can retry a quiz and see an explanation.
5. A fretboard task displays the correct string/fret/note relationship.
6. A rhythm task provides a count-in and visible beat/metronome guidance.
7. A learner can pause and resume a lesson.
8. Progress survives a page refresh.
9. A failed gate explains what to revisit and does not block access to practice.
10. The AI coach can explain a lesson using current context without claiming unobserved playing data.
11. A learner can work through all sections of the beginner Live Forever arrangement and complete a guided full run-through.
12. The application remains useful when the AI provider is unavailable.

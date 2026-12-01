# Data Contracts — Oasis Bass Coach Phase 1

These are domain contracts, not a mandate to implement every interface in the first commit. Keep them small, validated and versioned. Agents must coordinate any shared-contract changes.

## 1. Core primitives

```ts
export type BassStringNumber = 1 | 2 | 3 | 4;
// String 1 = G (highest); 2 = D; 3 = A; 4 = E (lowest).

export type ExerciseDifficulty = "beginner" | "developing" | "intermediate";

export interface TuningString {
  stringNumber: BassStringNumber;
  openMidiNote: number;
  noteName: string;
  frequencyHz: number;
}

export interface BassTuning {
  id: string;
  name: string;
  referenceA4Hz: number;
  strings: TuningString[];
}

export interface FretboardPosition {
  stringNumber: BassStringNumber;
  fret: number;
  midiNote: number;
  noteName: string;
  octave: number;
}
```

Standard four-string tuning:
- String 4 E1: MIDI 28, approximately 41.203 Hz.
- String 3 A1: MIDI 33, 55 Hz.
- String 2 D2: MIDI 38, approximately 73.416 Hz.
- String 1 G2: MIDI 43, approximately 97.999 Hz.

## 2. Audio observations

Phase 1 uses the pitch observation contract only for the standalone tuner. Note-onset observations and exercise-level performance events are reserved for the later full audio practice engine. Do not connect tuner readings to exercise scoring in Phase 1.

```ts
export interface AudioInputStatus {
  deviceId: string | null;
  deviceLabel: string | null;
  permission: "unknown" | "granted" | "denied";
  state: "idle" | "requesting" | "active" | "unavailable" | "error";
  sampleRateHz?: number;
  inputLevelRms?: number;
  errorCode?: string;
  errorMessage?: string;
}

export interface PitchObservation {
  timestampMs: number;
  frequencyHz: number | null;
  midiNote: number | null;
  noteName: string | null;
  centsDeviation: number | null;
  confidence: number;
  voiced: boolean;
}

export interface NoteOnsetObservation {
  timestampMs: number;
  strength: number;
  confidence: number;
}
```

Confidence must be normalised and documented for the selected algorithm. Do not interpret a low-confidence pitch as a definitive wrong note.

## 3. Exercise definitions

```ts
export type ExerciseEvidenceType =
  | "knowledge-checked"
  | "fretboard-selection"
  | "learner-self-checked"
  | "guided-completion"
  | "tap-measured"
  | "tuner-measured";

export interface Phase1ExerciseCriteria {
  minimumCorrectAnswers?: number;
  requiredCorrectAnswerIds?: string[];
  minimumQualifyingAttempts?: number;
}

export interface ExerciseDefinition {
  schemaVersion: 1;
  id: string;
  title: string;
  description: string;
  objective: string;
  difficulty: ExerciseDifficulty;
  exerciseType: "open-string" | "single-note" | "coordination" | "string-crossing" | "note-identification" | "rhythm" | "root-fifth" | "phrase" | "song-section";
  evidenceType: ExerciseEvidenceType;
  tempoBpm?: number;
  countInBeats?: number;
  targetEvents?: TargetNoteEvent[];
  criteria?: Phase1ExerciseCriteria;
  feedbackHints?: string[];
}
```

Phase 1 exercise criteria must only describe evidence that the exercise can actually collect. Do not attach bass note-accuracy, pitch-confidence or bass-playing timing thresholds to Phase 1 physical exercises.

## 4. Phase 2+ audio performance contracts

The following contracts are reserved for the later audio practice engine. They must not be used to score Phase 1 exercises or infer that a learner played a note correctly.

```ts
export interface AudioPerformanceCriteria {
  minimumNoteAccuracyPercent?: number;
  maximumMedianTimingErrorMs?: number;
  minimumQualifyingAttempts?: number;
  minimumPitchConfidence?: number;
}

export type PerformanceStatus = "correct" | "incorrect" | "missed" | "uncertain";

export interface PerformanceEvent {
  targetEventId: string;
  targetMidiNote: number;
  detectedMidiNote: number | null;
  targetTimeMs: number;
  detectedTimeMs: number | null;
  timingErrorMs: number | null;
  pitchConfidence: number;
  status: PerformanceStatus;
}

export interface ExerciseAttemptMetrics {
  noteAccuracyPercent: number | null;
  medianAbsoluteTimingErrorMs: number | null;
  missedNotes: number;
  incorrectNotes: number;
  uncertainNotes: number;
  completed: boolean;
  durationMs: number;
}
```

Do not infer physical technique, muting or hand posture from these audio-only contracts. Phase 1 may record tap timestamps for a tap exercise, but those are not bass-playing performance events.
## 5. Curriculum

```ts
export interface SkillModule {
  id: string;
  title: string;
  description: string;
  order: number;
  prerequisiteModuleIds: string[];
  lessonIds: string[];
  gateIds: string[];
  estimatedPracticeMinutes?: number;
}

export interface LessonDefinition {
  id: string;
  moduleId: string;
  title: string;
  objective: string;
  prerequisiteSkillIds: string[];
  exerciseIds: string[];
  estimatedMinutes: number;
}

export interface SkillDefinition {
  id: string;
  title: string;
  description: string;
  prerequisiteSkillIds: string[];
  relatedLessonIds: string[];
}

export interface ProgressionGate {
  id: string;
  title: string;
  description: string;
  prerequisiteSkillIds: string[];
  requiredExerciseIds: string[];
  minimumQualifyingAttempts: number;
  criteria: ExerciseCriteria;
}

export interface LearnerProgress {
  schemaVersion: 2;
  completedLessonIds: string[];
  completedExerciseIds: string[];
  masteredSkillIds: string[];
  masteredGateIds: string[];
  moduleStatuses: Record<string, "locked" | "available" | "in-progress" | "mastered">;
  nextRecommendedLessonId: string | null;
  updatedAt: string;
}
```

## 6. Song content

```ts
export interface SongSection {
  id: string;
  title: string;
  order: number;
  tempoBpm: number;
  events: TargetNoteEvent[];
  learningNotes?: string[];
}

export interface SongArrangement {
  schemaVersion: 1;
  id: string;
  title: string;
  artist: string;
  arrangementLevel: "beginner" | "developing" | "original";
  contentSource: "project-authored" | "user-supplied" | "licensed";
  sections: SongSection[];
}
```

Do not add copyrighted commercial tab content to the repository unless its use and redistribution are permitted. A project-authored exercise inspired by general bass-learning concepts must not be presented as an official transcription.

## 7. AI tutor context

```ts
export interface TutorContext {
  currentLessonId?: string;
  currentExerciseId?: string;
  masteredGateIds: string[];
  recentAttemptSummaries: ExerciseAttemptMetrics[];
  learnerQuestion: string;
}

export interface TutorResponse {
  text: string;
  sourceReferences?: Array<{ title: string; uri?: string }>;
  suggestedExerciseId?: string;
}
```

Tutor output is advisory. Measured values originate from the exercise engine and must not be fabricated by the model.

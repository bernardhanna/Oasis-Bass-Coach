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

Phase 1 uses shared pitch observations for tuner and practice modes. Practice mode additionally segments note onsets into events and compares them with exercise targets. Continuous pitch frames must not be scored as separate note events.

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

export interface DetectedNoteEvent {
  id: string;
  startedAtMs: number;
  endedAtMs: number | null;
  frequencyHz: number | null;
  midiNote: number | null;
  noteName: string | null;
  pitchConfidence: number;
  onsetConfidence: number;
  status: "candidate" | "confirmed" | "uncertain";
  qualityFlags: string[];
}

export interface AudioCalibration {
  deviceId: string | null;
  browserKey: string;
  sampleRateHz: number;
  inputLatencyMs: number | null;
  outputSchedulingLatencyMs: number | null;
  timingCalibrationStatus: "not-run" | "passed" | "failed" | "unsupported";
  calibratedAt: string | null;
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
  | "tuner-measured"
  | "audio-note-measured";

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
  audioCriteria?: AudioPerformanceCriteria;
  audioRequired?: boolean;
  feedbackHints?: string[];
}
```

Phase 1 exercise criteria must only describe evidence that the exercise can actually collect. Do not attach bass note-accuracy, pitch-confidence or bass-playing timing thresholds to Phase 1 physical exercises.

## 4. Phase 1 audio performance contracts

These contracts describe measurable pitch and onset evidence. They do not prove physical fingering, exact string/fret position, muting or posture. Audio criteria are valid only for exercises that explicitly require audio input and have passed the relevant device/browser calibration.

```ts
export interface AudioPerformanceCriteria {
  minimumNoteAccuracyPercent?: number;
  maximumMedianAbsoluteOnsetErrorMs?: number;
  minimumQualifyingAttempts?: number;
  minimumPitchConfidence?: number;
  minimumAssessedTargetCoveragePercent?: number;
  maximumPitchDeviationCents?: number;
  timingCalibrationRequired?: boolean;
}

export type PerformanceStatus = "correct" | "incorrect" | "missed" | "uncertain" | "extra";

export interface PerformanceEvent {
  targetEventId: string | null;
  detectedEventId: string | null;
  targetMidiNote: number | null;
  detectedMidiNote: number | null;
  targetTimeMs: number | null;
  detectedTimeMs: number | null;
  timingErrorMs: number | null;
  pitchConfidence: number;
  onsetConfidence: number;
  pitchDeviationCents: number | null;
  status: PerformanceStatus;
}

export interface ExerciseAttemptMetrics {
  targetNoteCount: number;
  assessedTargetNoteCount: number;
  targetCoveragePercent: number | null;
  correctNotes: number;
  incorrectNotes: number;
  missedNotes: number;
  uncertainNotes: number;
  extraNotes: number;
  noteAccuracyPercent: number | null;
  medianAbsoluteOnsetErrorMs: number | null;
  timingAssessmentStatus: "available" | "uncalibrated" | "unsupported" | "insufficient-evidence";
  completed: boolean;
  durationMs: number;
}

export interface TargetNoteEvent {
  id: string;
  midiNote: number;
  startTimeMs: number;
  durationMs?: number;
  stringNumber?: BassStringNumber;
  fret?: number;
  velocityHint?: number;
  label?: string;
}
```

A detected pitch can confirm note identity but cannot prove the intended string/fret where the same pitch is available at multiple positions. Target duration is a visual/metronome guide in Phase 1, not a graded audio criterion. Low-confidence detections must be uncertain, never forced into correct/incorrect.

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
  contentSource: "project-authored" | "user-imported" | "user-authored";
  sections: SongSection[];
}
```

This is a personal-use learning project; do not build a licensing or marketplace subsystem. Locally imported/user-provided song material should stay outside the public source repository by default and must not be redistributed. Preserve source/author metadata for the learner's own organisation. Do not imply that a project-authored exercise is an official transcription.

## 7. AI tutor context

```ts
export interface TutorContext {
  currentLessonId?: string;
  currentExerciseId?: string;
  masteredGateIds: string[];
  recentAttemptSummaries: ExerciseAttemptMetrics[];
  latestAudioAttempt?: ExerciseAttemptMetrics;
  learnerQuestion: string;
}

export interface TutorResponse {
  text: string;
  sourceReferences?: Array<{ title: string; uri?: string }>;
  suggestedExerciseId?: string;
}
```

Tutor output is advisory. Measured values originate from the exercise engine and must not be fabricated by the model.

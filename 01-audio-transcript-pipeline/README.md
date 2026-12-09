# 1. Human-in-the-Loop Dataset Pipeline

**Goal:** turn the audio recordings of a hands-on training session into a structured, time-segmented training dataset for the lab's vision-language / vision-language-action (VLM/VLA) research, with a person reviewing only the uncertain parts.

Each time segment of the output records:
1. What the engineer did
2. What the engineer said
3. Student questions and their responses
4. Observer notes

## Pipeline

```
Audio source A ──┐
                 ├─► 1. transcribe + word timing + diarize (per source)
Audio source B ──┘
        │
        ▼
2. Sync both recordings onto a shared clock (cross-correlation)
3. Match speakers across sources (voice-similarity matching)
4. Assign roles (dominant speaker = instructor; others = students)
5. Merge sources, drop duplicates, keep the higher-confidence version
6. Semantic cross-check: an LLM reviews low-confidence segments
7. Export flagged segments to a review sheet (human marks True / False)
8. Generate the final structured dataset
```

The LLM check (step 6) catches cases where the acoustic labeling is internally consistent but attributed to the wrong person.

## Evaluation and improvements

**Speech-to-text benchmark.** I compared four speech-to-text models on a 10-minute clip against a human reference transcript.

| Model | Implementation | Word error rate |
|-------|----------------|-----------------|
| **Whisper large-v3** | WhisperX | **0.112** |
| faster-whisper (large-v3) | CTranslate2 | 0.205 |
| Vosk | `vosk-model-en-us-0.22` (Kaldi) | 0.269 |
| Wav2Vec2 | `facebook/wav2vec2-large-960h-lv60-self` | 0.481 |

WER was computed with `jiwer` after lower-casing, removing punctuation and normalizing whitespace. I chose Whisper large-v3 through WhisperX, which also provides word-level timestamps.

**Instructor-vs-student check.** I compared a rule-based check with the LLM check on 19 hand-verified segments.

| Method | Precision | Recall |
|--------|-----------|--------|
| Rule-based | 50% | 25% |
| LLM | 15.4% | 50% |

Because they fail differently, the pipeline runs the rule-based check first and then the LLM check.

**Other fixes**
- Applied my review corrections (4 real errors) and fixed the structured output, so bare "Okay" / "Yeah" are no longer counted as student questions, and each question is paired with its reply.
- Recovered a dropped spoken number by re-transcribing silent gaps. Recovering *all* text that way made results worse, so the recovery is limited to numbers.
- Built a subject-matter-expert (SME) review sheet and a one-command pipeline runner with an environment check.

## Results

- The generated dataset reached **100% agreement** with the manually created reference dataset on the validation sample.
- Very few errors in instructor/student role assignment.

## What I learned

- Two imperfect checks with different failure modes can be combined into a better pipeline than either alone.
- Human review works best when it is targeted: only low-confidence segments go to a person.


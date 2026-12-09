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

- **Measure before choosing.** Benchmarking four speech-to-text models on the same clip, against a human reference, made the choice obvious: Whisper large-v3 had about half the error of the next best. Without the benchmark I would have picked on reputation.
- **Two imperfect checks can beat one.** The rule-based check was precise but missed a lot; the LLM check caught more but raised many false alarms. Running the rule-based check first and the LLM second used the strengths of both.
- **Human review works best when targeted.** Sending only low-confidence segments to a reviewer kept the human effort small while still catching real errors.
- **Multi-source audio needs alignment first.** Two devices recording the same session start at different times; syncing them with cross-correlation was the step that made merging and speaker matching possible.
- **Make it easy to run.** A one-command runner and an environment check made the pipeline usable by someone other than me.

## Mistakes and what I'd do differently

- **Short replies counted as questions.** My first output counted bare "Okay" and "Yeah" as student questions, and some questions weren't paired with their replies. I only noticed during manual review. *Next time:* write the output rules (what counts as a question) before building the export, and test them on a few hand-labeled examples.
- **Over-correcting made things worse.** After finding a dropped spoken number ("81"), I re-transcribed all silent gaps, but recovering *all* text added noise and lowered accuracy. I limited recovery to numbers. *Lesson:* fix the specific failure, then re-measure, instead of applying a broad fix.
- **Trusting an LLM check too early.** On 19 hand-verified segments the LLM check had only 15.4% precision. Used alone, it would have flagged mostly correct segments. *Lesson:* validate an LLM judge against human labels before relying on it.
- **A simple role heuristic.** "The person who speaks most is the instructor" worked for this session but won't hold for every recording. *Next time:* treat it as a default that a human confirms.
- **Messy runtime numbers.** My first runtime measurements weren't clean enough to report and had to be rerun. *Next time:* fix the hardware, input and warm-up conditions before timing anything.

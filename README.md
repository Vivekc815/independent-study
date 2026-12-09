# Independent Study with Dr. Kang (Fall 2026)

**Vivek Chenganassery** · MS Computer Science, University of Florida
Independent study with **Dr. Kang** at the University of Florida.

This repository documents what I built, tested and learned during the semester. It covers four areas of work: a human-in-the-loop dataset pipeline, eye-tracking analysis, vision-model research, and lab data collection.

> **Note on data:** Lab recordings, participant data, annotation data and internal lab code are not included. This repo has write-ups, methods and results summaries only.

## Projects

| # | Project | Period | Key tools |
|---|---------|--------|-----------|
| 1 | [Human-in-the-loop dataset pipeline](01-audio-transcript-pipeline/) | Aug – Sep 2026 | Whisper large-v3, speaker diarization, cross-correlation sync, LLM verification |
| 2 | [Tobii Pro eye-tracking](02-tobii-eye-tracking/) | Oct 2026 | Tobii Pro Lab, Tobii Pro Glasses 3, I-VT fixation filter, AOI metrics |
| 3 | [Computer vision and VLM exploration](03-cv-vlm-exploration/) | Oct 2026 | Meta SAM 3, Qwen2.5-VL, Molmo, Florence-2, Gemma 3, InternVL3 |
| 4 | [Lab data-collection support](04-lab-data-collection/) | Oct – Nov 2026 | Tobii glasses, microphones, DSLR, GoPro |

## Timeline

| Period | Focus |
|--------|-------|
| Late Aug – early Sep | Built the audio-to-dataset pipeline with human review |
| Sep 11 – Sep 25 | Benchmarked 4 speech-to-text models; rule-based vs LLM speaker check; SME review sheet |
| Early Oct | New direction with Dr. Kang: eye-tracking and computer vision; studied SAM 3 |
| Mid – late Oct | Completed the Tobii Pro Lab workflow on a Glasses 3 recording; VLM shortlist and test plan |
| Oct 31 – Nov 13 | Learned the lab's data-collection equipment and trained other students to use it |

## Skills used

Python · speech-to-text (Whisper) · speaker diarization · LLM-based verification · evaluation (WER, precision/recall) · human-in-the-loop review design · eye-tracking analysis (fixations, heatmaps, AOIs) · vision foundation models (SAM 3, VLMs) · technical training

## Biggest lessons from the semester

1. **Measure before choosing.** Benchmarks against a human reference, not reputation, decided which speech-to-text model to use.
2. **Validate AI checks against human labels.** An LLM check looked useful until I measured its precision on hand-verified data.
3. **Fix the specific problem, then re-measure.** A broad fix for missing words made accuracy worse; a narrow fix for numbers worked.
4. **Plan data collection around the analysis.** Eye-tracking results depend on how the recording was planned, not just on the software.
5. **Write things down so others can repeat them.** One-command scripts, checklists and short guides make work usable beyond the person who built it.

Each project folder has its own *What I learned* and *Mistakes and what I'd do differently* sections.

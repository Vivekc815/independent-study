# 3. Computer Vision and VLM Exploration

**Goal:** find models that can detect and segment objects in lab scenes, to pair with eye-tracking data. 

## Meta SAM 3 (Segment Anything Model 3)

- Released by Meta as open source (Nov 2025). A foundation model for **promptable concept segmentation**: give it a short phrase (e.g. "cup") or an example image, and it finds, segments and tracks **every** instance of that concept in an image or video.
- Detection, segmentation and tracking happen in one model. SAM and SAM 2 segmented one object per prompt; SAM 3 takes an open-vocabulary noun phrase and returns all matching objects.
- Keeps SAM 2's visual prompts (positive/negative clicks), so mistakes can be corrected with follow-up prompts.

**Why it fits this work:** segment the objects in each frame of an eye-tracking video, then map each gaze point to the object under it.

## VLM shortlist

| Model      | Why it's on the list                       |
| ---------- | ------------------------------------------ |
| Qwen2.5-VL | Strong general image understanding         |
| Molmo      | Can point to objects as (x, y) coordinates |
| Florence-2 | Small and fast; detection and captioning   |
| Gemma 3    | Open multimodal model                      |
|            |                                            |

## What I learned

- How segmentation models evolved: SAM and SAM 2 segment one object per prompt, while SAM 3 finds **every** instance of a concept from a short text phrase, and can track it across video.
- **Segmentation models and VLMs do different jobs.** SAM 3 gives precise object masks; VLMs describe scenes, list objects and reason about actions. For eye-tracking, the two are complementary: masks to know *which object* is under the gaze point, a VLM to explain *what the person is doing*.
- Reading the paper, model card and example notebooks first saved time when deciding which models were worth trying.

## Mistakes and what I'd do differently

- **Too much reading, not enough running.** I spent most of this phase studying models rather than testing them on lab images. *Next time:* run a quick test on 2–3 real frames early, even if rough, to see what works.
- **Compare models on the same test.** It's easy to judge models from their demos, which are chosen to look good. *Lesson:* define one small test set and the same prompts for every model before comparing them.

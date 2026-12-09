# 2. Tobii Pro Eye-Tracking

**Goal:** learn the Tobii Pro Lab workflow end to end, so the lab can analyse where people look during hands-on tasks.

## Workflow I completed

Using a 24-second **Tobii Pro Glasses 3** recording of a lab desk scene:

1. Imported the recording into a new Pro Lab project.
2. Replayed it with the gaze overlay and applied the **Tobii I-VT (Attention)** fixation filter.
3. Imported a snapshot image of the desk scene.
4. Mapped fixations onto the snapshot manually, skipping fixations that fell outside it.
5. Generated a **heatmap**, a **gaze plot** (scan path) and an **opacity map**.
6. Drew **Areas of Interest (AOIs)** around the main objects and exported an AOI metrics report over a Time of Interest.

| Output | What it shows |
|--------|---------------|
| Heatmap | Where attention concentrated |
| Gaze plot | Order and duration of fixations |
| Opacity map | Areas seen vs. not seen |
| AOI metrics | Total fixation duration, fixation count, time to first fixation, per object |

## Result

Most visual attention fell on the laptop screen, with brief fixations on a bag on the desk and the wall switch.

## Challenges

- **Head movement limits snapshot mapping.** The scene camera covers far more than one snapshot as the head turns, so fixations outside the snapshot are lost from the heatmap and metrics.
- **No automatic mapping.** The assisted real-world mapping option wasn't available in this installation, so mapping was manual: fine for short clips, slow for long ones.
- **Recordings need a planned task area.** Clean results need the snapshot taken first and the task kept inside it.

## Proposed next step

Run **SAM 3** segmentation on each video frame and look up the object under each gaze point. This labels what the person is looking at directly in the video and removes the need for a fixed snapshot. VLMs could then describe the scene and the action.

## What I learned

- The full Pro Lab workflow: importing Glasses 3 recordings, fixation filtering (I-VT), mapping gaze to a reference image, and producing heatmaps, gaze plots, opacity maps and AOI metrics.
- **Mobile eye-tracking is different from screen eye-tracking.** With head-mounted glasses, the scene keeps moving, so gaze has to be mapped back onto something fixed before it can be aggregated.
- Each visualization answers a different question: the heatmap shows *where* attention went, the gaze plot shows *in what order*, and AOI metrics turn it into numbers you can compare.

## Mistakes and what I'd do differently

- **No planned task area.** The recording wasn't planned around a single snapshot, so when the head turned, fixations fell outside it and were lost from the heatmap and metrics. *Next time:* take the snapshot first and keep the task inside that area.
- **Assumed automatic mapping would be available.** I expected the assisted mapping feature, but it wasn't in this installation, so all mapping was manual. That's fine for 24 seconds but won't scale. *Lesson:* check the tool's available features before planning the analysis.
- **Started with a very short clip.** Good for learning the workflow, but too short to show realistic attention patterns. *Next time:* record a planned test session that matches a real lab task.

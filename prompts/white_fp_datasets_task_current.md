## Goal

Inspect found public drone datasets whose images make rev6 (epoch 150) produce white or grey false positives (FPs), so they can be used as hard negatives. Download each dataset and measure this on its subset.

## Context

- FP_REASONS.md, reason 1.
- The earlier dataset research in this chat.
- Excluded: ICAERUS (reviewed, not an FP source).
- Model: rev6 epoch 140 (runs/civil_detector/yolo11s-rev6-960/weights/epoch140.pt).

## Datasets

- Phase 1, oblique or mixed view: VDD, Ruralscapes, AeroScapes, UAVid, Okutama-Action, SynDrone.
- If a dataset is already in /datasets3/datasets/armored_vehicle_project, reuse that copy.
- Phase 2, nadir view: start only after I review phase 1.

## Rules

1. Sample 300 images per dataset with seed 0. For video datasets, spread the frames across clips.
2. Rescale images so cars match the tankodrom median car area of about 540 px². Use EXIF altitude or the dataset's own car labels. If neither exists, use native resolution and say so.
3. Run predict_dataset.py over a full-frame grid of 960x544 crops, with --save_predictions True.
4. Review every unmatched prediction with conf above 0.2 and decide on it yourself: car, truck/bus/van, FP or unsure. Don't ask for extra labeling.
5. If the dataset has car labels, match predictions to them at IoU 0.4 first, then review only the unmatched boxes.
6. Main metric: white/grey FPs per image. Also report percentage of images with at least one.
7. If a download needs registration, a signed agreement, skip the dataset and note it in the table. Don't ask.
8. GPU: 0. Run inference on one dataset at a time.
9. Paths:
   - converter: convert/(dataset)[2yolo.py](http://2yolo.py)
   - config: configs/trains/multi_val_(dataset).yaml
   - review outputs: AV_detector_dataset_analysis/output/fp_analysis/(dataset)/
10. Repo path: (confirm whether /home/povazhukv/projects/AV_detector or /datasets3/code/povazhukv/AV_detector is the main one).

## Done means

1. Each dataset is in /datasets3/datasets/armored_vehicle_project/(dataset).
2. 300 samples per dataset are inferred and reviewed.
3. The results table is printed and added to FP_REASONS.md, sorted by the main metric in descending order. Columns:
   - dataset, view, scale used, images
   - predictions above 0.2, FPs, white/grey FPs, main metric
   - images with a white/grey FP
   - FP types seen
4. Renders of all 300 samples are in (prediction folder)/images/. Renders with at least one white/grey FP are also copied to (prediction folder)/images_white_fp/.

## Process

1. Read the repo docs first.
2. Build one shared converter template, config template and review script.
3. Give one dataset to each subagent.
4. Check every subagent report against Done means.
5. Stop only at a blocker that needs my decision.

## Goal

Check public drone datasets for images that make rev6 epoch 140 produce white or grey false positives (FPs) on open ground. Such images can serve as hard negatives. Download each dataset and measure this on a subset.

## Context

- FP_REASONS.md, reason 1 only. Big white containers and buildings are accepted detections (reason 2) and are not counted.
- The earlier dataset research in this chat.
- Excluded: ICAERUS (reviewed, not an FP source).
- Model: runs/civil_detector/yolo11s-rev6-960/weights/epoch140.pt

## Datasets

- Phase 1, oblique or mixed view: VDD, Ruralscapes, AeroScapes, UAVid, Okutama-Action, SynDrone.
- If a dataset is already in /datasets3/datasets/armored_vehicle_project, reuse that copy.
- Phase 2, nadir view: start only after I review phase 1.

## Rules

1. Sample 300 images per dataset with seed 0. For video datasets, spread the frames across clips.
2. Rescale images so cars match the tankodrom median car area of about 540 px². Use EXIF altitude or the dataset's own car labels; convert masks to boxes where needed. If neither exists, use native resolution and say so.
3. Run predict_dataset.py over a full-frame grid of 960x544 crops, with --save_predictions True.
4. If the dataset has vehicle labels, match predictions to them at IoU 0.4. Review the unmatched predictions with conf above 0.2. If there are no labels, review all of them.
5. Label each reviewed prediction yourself as one of: car, truck/bus/van, accepted container/building, FP, or unsure. Don't ask for extra labeling.
6. An FP counts as white/grey if it passes the HSV rule (inner_s below 45, inner_v_p90 above 170) and you confirm it by eye.
7. Main metric: white/grey FPs per image. Also report the percentage of images with at least one.
8. If a download needs registration, a signed agreement, an unofficial mirror, or more than 40 GB, skip the dataset and note it in the table. Don't ask.
9. Delete each archive after extracting it and checking it.
10. GPU 0. Subagents prepare their datasets in parallel. The main agent runs inference one dataset at a time.
11. Paths:
    - converter: AV_detector_dataset_analysis/convert/(dataset)2yolo.py
    - config: AV_detector_train/configs/trains/multi_val_(dataset).yaml
    - predictions: AV_detector_train/runs/civil_detector/yolo11s-rev6-960/predictions_(dataset)_300_ep140/
    - review outputs: AV_detector_dataset_analysis/output/fp_analysis/(dataset)/

## Done means

1. Each dataset is in /datasets3/datasets/armored_vehicle_project/(dataset).
2. 300 samples per dataset are inferred and reviewed.
3. The results table is printed and added to FP_REASONS.md, sorted by the main metric in descending order. Skipped datasets are listed below it with the reason. Columns:
   - dataset, view, scene type, scale used, images
   - predictions above 0.2, FPs, white/grey FPs, main metric
   - images with a white/grey FP
   - FP types seen
4. Renders of all 300 samples are in (predictions folder)/images/. Renders with at least one white/grey FP are also copied to (predictions folder)/images_white_fp/.

## Process

1. Read the repo docs first.
2. Build one shared converter template, config template and review script.
3. Give one dataset to each subagent.
4. Check every subagent report against Done means.
5. Stop only at a blocker that needs my decision.

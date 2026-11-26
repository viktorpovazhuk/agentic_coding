## Goal

<One or two sentences: what to find, measure or build, on which data and model, and what the result is used for.>

## Context

- <Reference doc and the part of it that is in scope. What is out of scope and not counted.>
- <Doc with sources, licenses and local copies. Use only facts from that doc or from official pages.>
- Excluded: <items already reviewed or rejected, with the doc that explains why>.
- Model: <path to weights>

## Inputs

- Phase 1, <selection criterion>: <item>, <item>, ... <Where links/details are.>
- If an item is already in <existing data root>, reuse that copy.
- Phase 2, <selection criterion>: start only after I review phase 1.

## Rules

1. Sampling: <N> <units> per item with seed <S>. <How to spread samples, e.g. across clips.>
2. Preprocessing: <scale/resolution/format rule and how to derive it>. If that is impossible, use <fallback> and say so.
3. Inference: run <script> <with these settings>, with <required flags>.
4. Matching: if labels exist, match predictions at IoU <x>. Review the unmatched predictions with conf above <c>. If there are no labels, review all of them.
5. Review: label each reviewed item yourself as one of: <class list>, or unsure. Don't ask for extra labeling.
6. Criterion: an item counts as <target type> if it passes <automatic rule> and you confirm it by eye.
7. Main metric: <metric>. Also report <secondary metric>.
8. Skip conditions: if <registration / signed agreement / unofficial mirror / size above X GB / ...>, skip the item and note it in the table. Don't ask.
9. Cleanup: <e.g. delete each archive after extracting and checking it>.
10. Resources: GPU <id>. <What subagents do in parallel; what the main agent runs sequentially.>
11. Paths:
    - <artifact>: <path with (item) placeholder>
    - <artifact>: <path with (item) placeholder>

## Done means

1. <Data is in place at (path)/(item).>
2. <N> samples per item are processed and reviewed.
3. The results table is printed and added to <doc>, sorted by the main metric in descending order. A reference to that table is inserted in <other doc>. Skipped items are listed below it with the reason. Columns:
   - <identity/description columns>
   - <count columns>, main metric
   - <secondary metric>
   - <qualitative column>
   Also add each checked item's result to <doc> under "<section>", in the <existing entry> format.
4. <Visual outputs: where all renders go, and which subset is also copied where.>

## Process

1. Read the repo docs first.
2. Build shared <templates/scripts> once.
3. Give one item to each subagent.
4. Check every subagent report against Done means.
5. Stop only at a blocker that needs my decision.

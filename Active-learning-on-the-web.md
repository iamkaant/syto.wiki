# Active learning on the web

Load a receptor and poses first (see [[Handbook on the web]]). Grading and the model are in the left column.

## Grading without a model

You can grade as soon as a pose is on screen; no model is needed.

- Press **b**, **m** or **g**, or use the **bad / maybe / good** buttons.
- Use the arrow keys to move between poses.
- Press **Results CSV** to download your grades, with the analysis of each pose you looked at.

Grades for a file are kept in your browser and offered again when you reload the same file.

## Training a model

1. Press **Analyse all poses**. This computes the features for every pose in the background; a progress bar shows how far it has got. In the browser it takes roughly 0.15 s per pose.
2. Grade some poses, covering good, maybe and bad.
3. Press **Train** (fits a committee of three ordinal MLPs with sparse-fingerprint variance flooring and grade-stratified early stopping).
4. Look at the list under **Look at these next** and click a row to jump to that pose.
5. Grade, train again, repeat.

With **Move to the next suggestion after grading** ticked, each grade takes you straight to the next suggested pose.

## Choosing what to look at next

The drop-down above the list has three settings:

| Setting | Shows you |
|---|---|
| what teaches the model most | Poses the model is least sure about |
| where it disagrees with you | Poses where its prediction differs from your grade |
| best predicted | The poses it predicts are best |

## Saving, loading and fine-tuning

- **Save party** downloads a JSON file with your grades, feature scaler and the trained model.
- **Load…** reads a saved party back. Grades for poses that are not in the current file are reported and skipped, not applied to the wrong pose. If the current file's poses are already analysed, the loaded model scores them immediately.
- **Fine-tuning on a new file:** when a loaded model came from another docking file, **Train** automatically switches to **Fine-tune** and adapts the loaded weights with L2-SP anchoring instead of retraining from scratch, even if you only grade a few new poses or a single class.
- **Results CSV** exports grades, predictions and the per-pose analysis as a table.

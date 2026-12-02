# Active learning in ChimeraX

You grade some poses, a model learns from your grades, and it tells you which poses are worth looking at next. It is a port of [AutoParty](https://github.com/keiserlab/autoparty). It is optional: nothing is loaded until you use it.

## The loop

```
hitpick learn collect      # analyse and featurise the poses (runs in the background)
                           # grade poses in ViewDock with g / m / b
hitpick learn train        # train on the grades given so far
hitpick learn next         # the poses worth grading now
```

Then grade the suggested poses, train again, and repeat.

Grades come from ViewDock's own **Rating** column (`good` / `maybe` / `bad`), so there is only one place your opinion is recorded. If you rate poses in ViewDock before running **Analyse poses**, the panel flags how many rated poses are waiting to be analysed and included. Without ViewDock, use `hitpick learn grade good`.

## The panel

Open **Tools → Binding Analysis → Hit Picking Learn**, or run `hitpick learn panel`. It has:

- **Status & progress bar:** counts of featurised and graded poses, a **Cancel** button during background analysis or training, and a warning banner if poses were rated in ViewDock before analysis.
- **This pose:** summary of the displayed pose, large **bad / maybe / good** buttons, and the **Move to the next suggestion after grading** checkbox (on by default).
- **Model:** **Analyse poses**, **Train** (switches to **Fine-tune** when a model loaded from another library is active), **Save…**, **Load…**, grade counts, the training/validation loss curve, and a collapsible **Docking score terms** chooser (**Apply** / **Auto** / **None**).
- **Look at these next:** strategy chooser, **Work this list in ViewDock** (with a batch-count box, default 20) to push the batch straight into ViewDock and grade down it with **b / m / g** without mid-batch re-ranking, and clickable suggestion rows.

Choose **Help** in the panel's context menu for the built-in guide; `help hitpick learn train` (or any other `hitpick learn` command) opens the command reference.

## Choosing what to look at next

| Strategy (panel label) | Command | Shows you |
|---|---|---|
| *what teaches the model most* | `hitpick learn next` | Poses the model is least sure about; grading these teaches it most |
| *where it disagrees with you* | `hitpick learn next strategy disagreement` | Graded poses where the model disagrees with your grade |
| *best predicted* | `hitpick learn next strategy prediction` | The ungraded poses it predicts are best |

## ViewDock prediction columns

Training, loading a model over analysed poses, or running `hitpick learn apply` populates three sortable columns in ViewDock:

| Column | Meaning |
|---|---|
| `HP Pred` | Predicted grade (`bad`, `maybe` or `good`) |
| `HP Pred Rank` | Continuous 0–2 expected grade — sort descending on this column to review poses from best to worst |
| `HP Uncert` | Committee disagreement (variance) |

## Model details

The learner fits a committee of three small neural networks (ordinal thermometer encoding) over the interaction fingerprint, ligand fingerprint, and selected descriptors/score terms. Sparse fingerprint bits use a standard-deviation floor so rare 1-in-N bits do not overwhelm common features as the graded set grows, and early stopping uses a grade-stratified validation split so minority `good` poses remain represented under heavy class imbalance.

## Score terms

The model can use up to seven docking score terms as inputs. For DOCK 3 mol2 files the terms are recognised automatically. For other programs, open **Docking score terms** in the panel and pick them; identifiers such as rank or pose number are marked unusable so they cannot leak into the model. Changing terms rewrites only those columns (no re-analysis needed) and requires retraining. With no usable score terms, the model learns from interactions and ligand features alone.

## Rating by exception

If you walked through an entire list and only marked the poses you rejected, the panel offers a banner to treat the remaining unrated poses as **good** (`hitpick learn assume`). Only use this on a finished list. Assumed grades are tracked separately from manual grades and can be removed at any time via the panel's **undo** link or `hitpick learn assume forget true`.

## Saving, loading and fine-tuning

- **JSON model file (`Save…` / `Load…`):** writes and reads one JSON file containing grades, feature scaler, and the trained committee.
- **Continual fine-tuning across libraries:** when you load a saved JSON model into a new docking session or compound library whose poses are already analysed, Syto scores all poses and updates ViewDock immediately, and switches **Train** to **Fine-tune**. Grading additional poses (even a handful, or a single class such as false positives) and pressing **Fine-tune** continues from the loaded weights using L2-SP anchoring instead of retraining from scratch, preserving prior knowledge. Reloading a model into the *same* full dataset trains from scratch on the combined grades as usual.
- **ChimeraX sessions (`.cxs`):** saving a `.cxs` session preserves your manual/assumed grades and score-term selection (under 100 kB) without embedding the large model weights (~39 MB) or pose feature matrices. On reopen, run **Analyse poses** and **Train** to rebuild the model from the restored grades, or use **Load…** to reload a saved JSON model.

## Other commands

| Command | What it does |
|---|---|
| `hitpick learn status` | State of the model and how many poses are graded |
| `hitpick learn worklist` | Queue top suggestions into ViewDock (`off true` restores the full table) |
| `hitpick learn apply` | Write the predictions into the ViewDock table |
| `hitpick learn terms` | Inspect or choose docking score terms (`auto` / `none` / names) |
| `hitpick learn assume` | Treat unrated poses as `good` (`forget true` undoes it) |
| `hitpick learn save party.json` | Save grades and trained model |
| `hitpick learn load party.json` | Load grades and model (scores analysed poses immediately; enables fine-tuning on new libraries) |
| `hitpick learn cancel` | Stop background analysis or training |

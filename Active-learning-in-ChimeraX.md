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

Grades come from ViewDock's own **Rating** column (good / maybe / bad), so there is only one place your opinion is recorded. Without ViewDock, use `hitpick learn grade good`.

## The panel

**Tools → Binding Analysis → Hit Picking Learn**, or `hitpick learn panel`. It has:

- large **bad / maybe / good** buttons for the displayed pose;
- a ranked list of what to look at next (click a row to jump to that pose);
- the training curve;
- a chooser for which docking score terms the model may use;
- save and load.

By default, grading moves straight on to the next suggestion.

Choose **Help** in the panel's context menu for the built-in guide; `help hitpick learn train` (or any other `hitpick learn` command) opens the command reference.

## Choosing what to look at next

| Strategy | Shows you |
|---|---|
| `hitpick learn next` | Poses the model is least sure about; grading these teaches it most |
| `hitpick learn next strategy disagreement` | Poses where the model disagrees with your grade |
| `hitpick learn next strategy prediction` | The poses it predicts are best |

## Score terms

The model can use docking score terms as inputs. For DOCK 3 mol2 files the terms are recognised automatically. For other programs, pick the terms in the panel; identifiers such as rank or pose number are excluded so they cannot leak into the model. With no usable score terms, the model learns from interactions and ligand features alone.

## Other commands

| Command | What it does |
|---|---|
| `hitpick learn status` | State of the model and how many poses are graded |
| `hitpick learn apply` | Write the predictions into the ViewDock table |
| `hitpick learn save party.json` | Save grades and model |
| `hitpick learn load party.json` | Load them back |
| `hitpick learn cancel` | Stop background analysis or training |

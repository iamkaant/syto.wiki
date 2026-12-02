# Handbook in ChimeraX

Install **Syto** from the ChimeraX Toolshed (**Tools → More Tools…**).

## Start

```
open receptor.pdb
open poses.mol2          # ViewDock opens automatically
hitpick setup            # perceive the receptor, once
hitpick analyze          # analyse the displayed pose and draw it
```

Open the panel from **Tools → Binding Analysis → Hit Picking Handbook**. With ViewDock running, each pose is analysed as you step through the table.

Help is built in: choose **Help** in the panel's context menu, or type `help hitpick` for every command with its options.

## What gets drawn

Interactions are drawn by default as opaque coloured dashed lines (so they stay visible behind semi-transparent surfaces), one colour per type: hydrogen bonds, charged hydrogen bonds, salt bridges, π-stacking (parallel and T-shaped), cation–π, halogen bonds, and metal coordination. Coordinated metal ions are treated as coordination bonds rather than steric clashes. Weak C–H hydrogen bonds and hydrophobic contacts are available but off by default. Clashes are drawn in red (dark red for severe clashes, orange for intramolecular ligand clashes), and carbon-bound pocket hydrogens are hidden to keep the pocket readable.

The panel lists every interaction with its quality bar, its colour, the measured distance and angles, and flags such as "D-H···A 128°, well off linear". Click a row to highlight its atoms.

## Stranded H-bond donors and acceptors

A stranded atom is a buried N or O donor or acceptor with no hydrogen-bond partner (using a 120° D–H···A angle cutoff matching H-bond detection) and no open direction where a water molecule could hydrogen-bond. Ligand atoms and pocket atoms that the ligand buries are both checked.

Each one gets an opaque magenta wire cage in the 3D view and a two-line label, "stranded" over "donor" or "acceptor". The panel lists them in a warning card; click a row to select the atom.

There are two settings, in the panel's **Display** section:

| Setting | Default |
|---|---|
| Highlight stranded H-bond donors | on |
| Highlight stranded H-bond acceptors | off |

Acceptors are off by default because they are flagged more often, and more often harmlessly. The same settings as a command:

```
hitpick stranded donors true acceptors true
hitpick stranded acceptors false
```

## Panel controls

- **Top bar:** **Analyse pose** analyses the displayed pose (`hitpick analyze`); **Re-read receptor** re-perceives the receptor (`hitpick setup`) if you edited or switched receptor models.
- **Interactions shown** (collapsible): checkboxes for all 10 interaction types (`hitpick show` / `hitpick hide`).
- **Display** (collapsible): checkboxes for distance/angle labels, literature limits in labels, clashes & strain, basicity scale plots, detail in the hover balloon, automatic atom explanation on selection, stranded donors/acceptors, and **Show the residues being contacted** (`hitpick reveal`). Below them are the **Line width** slider, the within-limits / off-ideal / edge legend, and buttons to **Label pK<sub>BHX</sub>**, **Label pK<sub>BH+</sub>**, or **Clear labels** in 3D.
- Both fold sections remember whether you left them open or closed and summarise active settings in their header when collapsed. Detach the panel with `hitpick panel` and widen it to switch to a two-column layout (pose & controls on the left; clicked-atom handbook entries, basicity scale and torsion profile on the right).

## Ask about an atom

Ctrl-click a single atom. The panel shows its chemical role, highlights the whole group it belongs to, and lists the handbook entries for it, including where it sits on the pK<sub>BHX</sub> hydrogen-bond basicity scale (and pK<sub>BH+</sub> when protonation at pH 7.4 changes the answer). Every value names the paper and table it came from.

`hitpick autoexplain false` turns this off. To use a dedicated mouse button instead:

```
mousemode right "hit picking handbook"
```

Hovering also works: an atom gives its role and basicity, an interaction line gives its measured terms against the limits, a clash gives its overlap, and a rotatable bond gives its torsion. `hitpick hover false` restores ChimeraX's own balloon.

## Rotatable bonds and torsions

- **Rotatable bonds:** a summary card reports the ligand's rotatable-bond count and warns when there are more than 10 total or more than 5 consecutive rotatable bonds (Veber *et al.*, 2002).
- **Torsions worth a look:** lists every flagged rotatable torsion, worst first. Rows are noted at 1.5 kcal/mol and shown in orange above 3 kcal/mol over that bond class's own QM minimum. Click a row to select the bond and plot its QM energy profile under the list.

`hitpick torsions` prints the same list to the log; `hitpick torsions true` lists every rotatable bond.

## Useful commands

| Command | What it does |
|---|---|
| `hitpick report` | Text listing with geometry, flags, clashes, rotatable bonds, torsions and stranded atoms |
| `hitpick show all` / `hitpick hide hydrophobic weak_hbond` | Choose interaction types (including `metal_coordination`) |
| `hitpick clashes true` | Draw van der Waals clashes |
| `hitpick stranded donors true acceptors false` | Choose which stranded atoms are highlighted |
| `hitpick limits true` | Put the literature limits in the labels |
| `hitpick lengths false` | Hide the distance labels |
| `hitpick labels pKBHX` / `hitpick labels off` | Basicity values on ligand atoms |
| `hitpick width 0.05` | Thinner lines |
| `hitpick reveal true` | Display the residues the interactions point at |
| `hitpick panel` | Detach the panel; widen it for two columns |
| `hitpick clear` | Remove the drawings |
| `help hitpick` | The full command reference |

## ViewDock columns

Five geometry columns are added to the ViewDock table: `HP H-Bonds`, `HP Salt`, `HP Stack`, `HP Good` and `HP Clash`. `HP Good` counts interactions comfortably inside their literature limits (quality ≥ 0.55). `HP Clash` is the worst overlap in Å. Sort on `HP Good`, but read it next to `HP Clash`.

When an active-learning model is trained or loaded, three prediction columns are added as well (`HP Pred`, `HP Pred Rank`, `HP Uncert`) — see [[Active learning in ChimeraX]].

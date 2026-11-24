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

Interactions are drawn as coloured dashed lines, one colour per type: hydrogen bonds, charged hydrogen bonds, salt bridges, π-stacking, cation–π and halogen bonds. Clashes are drawn in red.

The panel lists every interaction with its quality bar, its colour, the measured distance and angles, and flags such as "D-H···A 128°, well off linear". Click a row to highlight its atoms.

## Stranded H-bond donors and acceptors

A stranded atom is a buried N or O donor or acceptor with no hydrogen-bond partner: water cannot reach it in this pose and nothing replaces the water. Ligand atoms and pocket atoms that the ligand buries are both checked.

Each one gets a faint magenta cage in the 3D view and a two-line label, "stranded" over "donor" or "acceptor". The panel lists them in a warning card; click a row to select the atom.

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

## Ask about an atom

Ctrl-click a single atom. The panel shows its chemical role, highlights the whole group it belongs to, and lists the handbook entries for it, including where it sits on the pKBHX hydrogen-bond basicity scale. Every value names the paper and table it came from.

`hitpick autoexplain false` turns this off. To use a dedicated mouse button instead:

```
mousemode right "hit picking handbook"
```

Hovering also works: an atom gives its role and basicity, an interaction line gives its measured terms against the limits, a clash gives its overlap, and a rotatable bond gives its torsion. `hitpick hover false` restores ChimeraX's own balloon.

## Torsions

The panel section **Torsions worth a look** lists every flagged torsion, worst first. Orange rows are measured above 3 kcal/mol over that bond class's own minimum. Click a row to select the bond and plot its QM energy profile under the list.

`hitpick torsions` prints the same list to the log; `hitpick torsions true` lists every rotatable bond.

## Useful commands

| Command | What it does |
|---|---|
| `hitpick report` | Text listing with geometry and flags |
| `hitpick show all` / `hitpick hide hydrophobic weak_hbond` | Choose interaction types |
| `hitpick clashes true` | Draw van der Waals clashes |
| `hitpick stranded donors true acceptors false` | Choose which stranded atoms are highlighted |
| `hitpick limits true` | Put the literature limits in the labels |
| `hitpick lengths false` | Hide the distance labels |
| `hitpick labels pKBHX` / `hitpick labels off` | Basicity values on ligand atoms |
| `hitpick width 0.05` | Thinner lines |
| `hitpick reveal true` | Display the residues the interactions point at |
| `hitpick panel` | Detach the panel; widen it for two or three columns |
| `hitpick clear` | Remove the drawings |
| `help hitpick` | The full command reference |

## ViewDock columns

Five columns are added to the ViewDock table: `HP H-Bonds`, `HP Salt`, `HP Stack`, `HP Good` and `HP Clash`. `HP Good` counts interactions comfortably inside their literature limits (quality ≥ 0.55). `HP Clash` is the worst overlap in Å. Sort on `HP Good`, but read it next to `HP Clash`.

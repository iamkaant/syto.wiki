# Handbook on the web

Open <https://kyrylch.uk/syto/>. Your files are read by the page in your browser and never leave your machine. After the first visit the page also works offline.

To run it locally instead, clone the repository and run `python tools/serve_web.py`. Opening `index.html` directly from disk does not work, because browsers block the page's worker for local files.

## Load

1. In the **Load** card, choose the receptor (PDB, with hydrogens) and the poses (mol2 or SDF, including V3000; format is detected from the file contents).
2. Press **Analyse**. The first pose is analysed and the view opens on the binding site, showing pocket residues along with pocket-local waters, ions and cofactors.

Step through poses with the ← → buttons, the arrow keys, or the pose list.

## The three columns

- **Left:** loading, pose selection, display settings, grading and the model.
- **Middle:** the 3D view (Mol\*).
- **Right:** the handbook panel, the same one the ChimeraX bundle uses.

Drag the bars between the columns to resize them. Widths and display settings are remembered.

## What gets drawn

Interactions are coloured dashed lines labelled with distance and quality: hydrogen bonds, charged hydrogen bonds, salt bridges, π-stacking, cation–π, halogen bonds, and metal coordination (coordinated metal ions are recognised as bonds rather than steric clashes). The colour key in the corner of the view names the types on screen. π-stacking and cation–π lines run to the ring centroid, where the measurement was made. Clashes are red.

In the right panel, **Current pose** lists every interaction with its quality bar and colour, followed by warning cards for clashes, stranded H-bond atoms, rotatable-bond count/flexibility (>10 total or >5 consecutive; Veber *et al.*, 2002), and strained torsions. Click an interaction row to fly the camera to that contact.

## Stranded H-bond donors and acceptors

A stranded atom is a buried N or O donor or acceptor with no hydrogen-bond partner (using a 120° D–H···A angle cutoff matching H-bond detection) and no open direction where a water molecule could hydrogen-bond. Each one is highlighted in magenta in the 3D view and listed in a warning card in the right panel; click a row to go to the atom.

Two checkboxes in the **Shown** card control them: **Highlight stranded H-bond donors** (on by default) and **Highlight stranded H-bond acceptors** (off by default, because acceptors are flagged more often and more often harmlessly). Changing either one re-analyses the pose.

## Ask about an atom or a bond

- **Click an atom:** the right panel shows its role and the handbook entries for it, with the basicity scale.
- **Click a bond:** if it is rotatable, its torsion is highlighted and its QM energy profile is plotted under **Torsions worth a look**. Ring, double and terminal bonds have no torsion and say so in the status line.
- **Click a row in "Torsions worth a look":** same as clicking that bond. Click it again, click empty space, or press **Reset view** to clear the highlight.

## Display settings (the "Shown" card)

| Setting | Effect |
|---|---|
| Type checkboxes | Which interaction types are computed and drawn |
| Labels on the lines | Distance and quality on each line |
| Colour key in the view | The legend in the corner |
| Clashes | Red clash lines |
| Highlight stranded H-bond donors | Mark buried donors with no partner (on by default) |
| Highlight stranded H-bond acceptors | Mark buried acceptors with no partner (off by default) |
| Pocket residues as sticks | Residues within 4.5 Å of the ligand |
| Name the pocket residues | One label per residue |
| Keep every pocket residue shown | Accumulate the pocket across poses instead of re-picking it for each one |
| Protein ribbon | The cartoon, hidden by default |
| sticks / lines / labels sliders | Stick thickness, line width, text size (the label slider also sizes residue names) |
| Reset view | Back to the binding site |

The small `build …` text at the top right identifies the version you are running; quote it when reporting a problem.

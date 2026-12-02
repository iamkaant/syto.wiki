# Syto

Syto helps with hit picking: it finds and scores the non-covalent interactions in a docked pose (including metal coordination), flags clashes, rotatable-bond flexibility, strained torsions and stranded hydrogen-bond donors, and shows the published reference data for whatever atom you click. It can also learn from the grades you give and suggest which poses to look at next.

There are two front ends over one engine, so both give the same answers:

- **ChimeraX bundle** (`ChimeraX-Syto`), working alongside ViewDock.
- **Web page** at <https://kyrylch.uk/syto/>. Nothing is uploaded; all the work happens in your browser tab.

## Guides

| | ChimeraX | Web |
|---|---|---|
| Handbook and interactions | [[Handbook in ChimeraX]] | [[Handbook on the web]] |
| Active learning | [[Active learning in ChimeraX]] | [[Active learning on the web]] |

## Getting help

- **In ChimeraX:** choose **Help** in the context menu of either panel, or type `help hitpick` for the command reference. `help hitpick stranded` (or any other `hitpick` command) opens the page at that command.
- **On the web:** these wiki pages are the manual.
- **Problems:** open an issue at <https://github.com/iamkaant/syto/issues>.

## What you need

- A receptor as a PDB file **with hydrogens**. Without them, hydrogen-bond angles cannot be measured.
- Docked poses as mol2 (DOCK output works directly) or SDF (V2000 or V3000), with explicit hydrogens.

## Reading the results

- **Quality** runs from 0 to 1 and says how close an interaction's geometry is to the published ideal. It is a ranking aid, not a free energy.
- There is deliberately **no single score**. Read the interaction counts next to the clashes and the pose itself.
- A **stranded** donor or acceptor is a buried N or O with no hydrogen-bond partner (120° D–H···A cutoff) and no open direction where a water molecule could hydrogen-bond. It is a heuristic: check the geometry before believing it.
- **Rotatable bonds** are counted per pose and flagged above 10 total or 5 consecutive rotatable bonds (Veber *et al.*, 2002).
- A torsion's cost comes from gas-phase QM scans. It is the intrinsic cost of the twist, not a verdict: a protein can pay a few kcal/mol for a better contact.

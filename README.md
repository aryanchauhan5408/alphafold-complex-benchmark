# Does AlphaFold 3 know when it is wrong?

Benchmarking predicted protein complexes against their experimental structures, and asking whether the confidence metrics identify the predictions that fail.

AlphaFold 3 returns a model for any set of sequences it is given, whether or not those proteins form a complex and whether or not it has seen anything like that complex before. The model is always physically plausible. The question this repository asks is narrower and more useful: **when the prediction is wrong, do the reported confidence metrics say so?**

Two systems were tested against deposited structures — one where the answer should be easy, and one containing an interface with no structural precedent in the retrieved templates.

---

## Headline result

Across every subunit measured, confidence tracked accuracy in the same direction, with no exceptions.

| Subunit and job | chain_pair_iptm | PAE min (Å) | Placement error (Å) |
| --- | --- | --- | --- |
| Ubiquitin on USP7 | 0.94 | 1.02 | 0.465 |
| Abraxas 2 on BRCC36 (2:2) | 0.83 | 1.15 | 1.44 |
| Abraxas 2 on BRCC36 (full) | 0.75 | 2.51 | 1.65 |
| BRCC45 on BRISC | 0.66–0.76 | 3.3–3.8 | 7.46 |
| SHMT2 on BRISC (6 chains) | 0.10–0.12 | 27–29 | 6.32, interface qualitatively wrong |
| SHMT2 on BRISC (8 chains) | 0.13–0.20 | 19–25 | 16–23 |

In this benchmark nothing above a minimum inter-chain PAE of roughly 10 Å was placed correctly, and nothing below 4 Å was placed wrongly. The metrics are usable as a filter.

The two PAE matrices below are the result in one picture. Dark green is a confident relative placement, pale is an uncertain one.

| BRISC core alone | BRISC with SHMT2 and BRCC45 |
| --- | --- |
| ![PAE matrix, BRISC core](brisc_fig5_pae_job2.png) | ![PAE matrix, full assembly](brisc_fig4_pae_job4.png) |

On the left every chain is confidently placed relative to every other. On the right the matrix splits into two confident islands that do not communicate: the BRISC core with BRCC45 in one, the SHMT2 homodimer in the other, with everything between them at 25 to 30 Å.

The structures agree. Grey is the deposited BRISC core, green the experimental SHMT2 dimer, red the modelled one, after superposing on BRCC36 alone.

![Experimental and modelled SHMT2](brisc_fig2_shmt2_misplaced.png)

---

## Method

Predictions were produced on the public [AlphaFold Server](https://alphafoldserver.com) from UniProt-derived sequences taken from the deposited entries, with no experimental coordinates supplied. Each prediction was compared with its reference structure in UCSF ChimeraX 1.13 using the same protocol:

1. Superpose the model on the reference using **one anchor chain only** (`matchmaker`), never the whole complex. Aligning on everything hides interface error by averaging it away.
2. Measure how far each remaining subunit then sits from its experimental position.
3. Measure the same subunit against the **other** copy in the reference. This is the control: it establishes the scale against which the first number should be read.
4. Count interface contacts in model and reference, subunit by subunit.
5. Read the confidence metrics from `summary_confidences_0.json` and check whether they anticipated what steps 2 to 4 found.

Step 3 matters. An absolute RMSD means little on its own; the same number is excellent for a small ligand and meaningless for a large subunit. Comparing against the wrong partner gives a floor.

Placement is reported as centre-of-mass displacement rather than RMSD. The deposited chains are incompletely resolved and the models are not, so the two atom sets differ and `rmsd` cannot be applied directly. The same bias inflates the models' contact counts throughout; the direction of every conclusion survives it, but absolute figures are approximate.

---

## Case 1 — USP7 catalytic domain with ubiquitin

Reference: **1NBF**, USP7 catalytic domain bound to ubiquitin aldehyde.

A deliberately easy case: a well-characterised deubiquitinase–ubiquitin pair, used to establish that the protocol works and to set a ceiling for what good looks like.

| Measurement | Pairs | Value |
| --- | --- | --- |
| USP7 catalytic domain, pruned | 332 | 0.455 Å |
| USP7 catalytic domain, all | 347 | 0.902 Å |
| Ubiquitin after anchoring on USP7 | 76 Cα | 0.465 Å |
| Ubiquitin against the non-partner copy | 76 Cα | 39.08 Å |

ipTM 0.94, pTM 0.93, minimum inter-chain PAE 1.02 Å, fraction disordered 0.02, no clashes. The lowest pLDDT in the model, 30.8, falls in terminal extensions, which is also where the prediction diverges most from the crystal.

The prediction is essentially correct and the metrics said so in advance.

---

## Case 2 — BRISC, and BRISC with SHMT2

Reference: **6R8F**, the human BRISC–SHMT2 complex determined by cryo-EM.

BRISC is a K63-specific deubiquitinase built around BRCC36, a JAMM-family metalloenzyme that is catalytically dependent on the pseudo-DUB Abraxas 2. SHMT2 inhibits the complex by binding across the BRCC36 active site. That inhibitory contact is the interesting case: it is regulatory rather than constitutive, and no structure of SHMT2 bound to anything resembling BRISC appears among the templates AlphaFold retrieved.

Four predictions were run, adding one component at a time, so that any loss of accuracy could be attributed to a specific addition rather than to size alone.

| Job | Composition | Chains |
| --- | --- | --- |
| 1 | BRCC36 + Abraxas 2 | 2 |
| 2 | BRCC36 + Abraxas 2, 2:2 | 4 |
| 3 | job 2 + SHMT2 | 6 |
| 4 | job 3 + BRCC45 | 8 |

### Results

| Job | BRCC36 anchor RMSD (Å) | Abraxas 2 (Å) | BRCC45 (Å) | SHMT2 (Å) | ipTM | pTM |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 0.786 | 1.54 | — | — | 0.82 | 0.80 |
| 2 | 0.671 | 1.44 | — | — | 0.79 | 0.79 |
| 3 | 0.709 | 2.03 | — | 6.32 | 0.42 | 0.47 |
| 4 | 0.691 | 1.65 | 7.46 | 16–23 | 0.51 | 0.55 |

Controls against the non-partner copy: Abraxas 2 59.1–59.6 Å, BRCC45 103.4 Å, SHMT2 39.9 Å.

Jobs 1 and 2 are nearly identical, so doubling the stoichiometry neither helps nor harms. Whatever degrades in jobs 3 and 4 is caused by what was added, not by the assembly getting larger.

The core itself is reproduced closely. Model in blue and gold, 6R8F in grey:

![BRISC dimer superposition](brisc_fig1_dimer.png)

### The SHMT2 interface is wrong in kind, not in degree

In job 3 the SHMT2 centre of mass lands 6.32 Å from its experimental position, which looks tolerable. Counting contacts shows that figure is misleading.

| Contacts with SHMT2 | BRCC36 ×1 | BRCC36 ×2 | Abraxas 2 ×1 | Abraxas 2 ×2 | Total |
| --- | --- | --- | --- | --- | --- |
| 6R8F | 14 | 0 | 13 | 0 | 27 |
| AlphaFold model | 52 | 37 | 11 | 0 | 100 |

In the deposited structure SHMT2 caps a single BRCC36–Abraxas 2 pair, contacting both subunits about equally. In the model it is wedged between the two BRCC36 copies, which carry 89 of its 100 contacts, and it barely touches Abraxas 2. The prediction has not placed SHMT2 slightly off; it has built a different interface.

### The metrics identified this without being told

`chain_pair_pae_min` between either SHMT2 chain and any BRISC chain is 27–29 Å in job 3 and 19–25 Å in job 4, against 2.8–5.0 Å within the BRISC core. `chain_pair_iptm` for those same pairs is 0.10–0.20, against 0.70–0.83 for BRCC36–Abraxas 2.

SHMT2's own fold is meanwhile the best-scoring part of the model (`chain_ptm` 0.81, the highest of any chain), and the SHMT2 homodimer interface scores 0.67–0.74. The model builds the protein well and the SHMT2 dimer well; it is specifically the attachment to BRISC that it cannot place, and that is exactly what the metrics flag.

Adding BRCC45 in job 4 raises overall ipTM from 0.42 to 0.51 entirely on BRCC45's account: BRCC45 scores 0.66–0.76 with PAE 3.3–3.8 Å, the same range as the core, and is placed 7.46 Å from its experimental position against a 103 Å control. SHMT2 does not improve; it moves further out.

---

## Why the SHMT2 interface fails

The templates AlphaFold Server retrieved, read from the `templates/` folder of each download, account for the whole pattern.

| Query chains | Templates retrieved |
| --- | --- |
| BRCC36 | 6GVW, 5CW6 |
| BRCC45 | 6GVW, 6ZM3, 2Q0V, 6CP2 |
| SHMT2 | 6QVG, 6M5O, 4PVF, 7BYI |

6R8F is not among them, so the comparison is not circular at the template level. 6GVW is the BRCA1-A complex, which shares the BRCC36 / Abraxas-fold / BRCC45 architecture with BRISC. Every SHMT2 template is a structure of SHMT2 on its own.

So the two interfaces with a structural precedent in the retrieved templates are the two that came out accurately, and the one interface with no precedent is the one that came out wrong. The confidence metrics separate these cases without being told which is which.

---

## Figures

| File | Shows |
| --- | --- |
| `fig1_global_superposition.png` | USP7–ubiquitin model on 1NBF, coloured by pLDDT |
| `fig2_interface.png` | USP7 catalytic triad and the ubiquitin C-terminal tail |
| `fig3_plddt.png` | USP7 model alone, coloured by pLDDT |
| `brisc_fig1_dimer.png` | BRISC dimer model (blue BRCC36, gold Abraxas 2) on 6R8F in grey |
| `brisc_fig2_shmt2_misplaced.png` | BRISC core in grey, experimental SHMT2 in green, modelled SHMT2 in red |
| `brisc_fig3_plddt.png` | Full eight-chain model coloured by pLDDT |
| `brisc_fig4_pae_job4.png` | PAE matrix, job 4 (all eight chains) |
| `brisc_fig5_pae_job2.png` | PAE matrix, job 2 (BRISC core only) |

In the BRISC structure figures, model regions below pLDDT 70 are hidden for legibility.

The two PAE matrices are the clearest single statement of the result. In job 2 the whole matrix is dark: every chain is confidently placed relative to every other. In job 4 the matrix splits into two confident islands that do not communicate — the BRISC core with BRCC45 in one, the SHMT2 homodimer in the other — with everything between them at 25 to 30 Å. The model shows SHMT2 docked onto BRISC; the matrix beside it says that placement carries no information.

---

## Reproducing this

Everything used here is public. No licensed software or laboratory data is required.

1. Fetch the sequences from RCSB, e.g. `https://www.rcsb.org/fasta/entry/6R8F`.
2. Submit them on the AlphaFold Server with the stoichiometries in the job table. Download the result and keep `*_model_0.cif` and `*_summary_confidences_0.json`.
3. In ChimeraX:

```
open 6r8f
info chains
open <path>/..._model_0.cif
hide #1,2 atoms; show #1,2 cartoons
matchmaker #2/A to #1/A
measure center #2/C
measure center #1/B
measure center #1/D
contacts #2/E restrict #2/A,B,C,D
contacts #1/K restrict #1/A,B,C,D
```

Chain identities differ between the model and the reference and must be checked with `info chains` before anything is measured. In 6R8F chains A and C are BRCC36, B and D are Abraxas 2, E and G are BRCC45, K and L are SHMT2. In the AlphaFold output chains are assigned by entity in submission order, so A and B are BRCC36, C and D are Abraxas 2, E and F are SHMT2, G and H are BRCC45. Assuming they match is the easiest way to get a wrong answer.

`sequences.fasta` and `chimerax_commands.cxc` in this repository contain exactly what was submitted and run.

---

## Limitations

- 6R8F was deposited in 2019 and 1NBF in 2003. Neither was retrieved as a template, but both may sit in the model's training data. This cannot be ruled out from the output files.
- Placement is centre-of-mass displacement, not RMSD, for the reason given under Method. Contact counts carry the same bias.
- Only `model_0` of the five returned models was analysed in each case.
- BRCC45 is deposited in 6R8F as 217 residues, of which about 85 are UNK and three are a residual expression tag. Only the 131 modelled residues were submitted, since AlphaFold cannot be given unassigned positions.
- BRCC36 is a Zn²⁺-dependent metalloenzyme and 6R8F contains zinc. No ions were supplied to any prediction. The effect of this on active-site geometry was not assessed here.
- MERIT40, the fifth BRISC subunit, is not resolved in 6R8F and was not modelled.

---

## Sources

- Hu M. et al. *Crystal structure of a UBP-family deubiquitinating enzyme in isolation and in complex with ubiquitin aldehyde.* Cell, 2002. (PDB 1NBF)
- Walden M., Tian L., Ross R.L., et al., Zeqiraj E. *Metabolic control of BRISC–SHMT2 assembly regulates immune signalling.* Nature, 2019. (PDB 6R8F)
- Abramson J. et al. *Accurate structure prediction of biomolecular interactions with AlphaFold 3.* Nature, 2024.
- Meng E.C. et al. *UCSF ChimeraX: Tools for structure building and analysis.* Protein Science, 2023.

All structures, sequences and software used here are publicly available. No unpublished or laboratory-generated data appears in this repository.

---

## Use and citation

The analysis, measurements, figures and written content in this repository are my own work. The underlying structures, sequences and predictions are public and freely available from the sources listed above.

No open licence is granted. If you would like to use or build on the analysis, please get in touch first and cite this repository.

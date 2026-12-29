# USP7–ubiquitin AlphaFold 3 benchmark

Benchmarking an AlphaFold 3 prediction of the USP7–ubiquitin complex against the experimental crystal structure 1NBF, and testing whether AlphaFold's own confidence metrics predicted the errors it made.

## Why this target

USP7 (ubiquitin carboxyl-terminal hydrolase 7) is a cysteine-protease deubiquitinase and an active oncology drug target. PDB entry **1NBF** contains its catalytic domain in complex with ubiquitin aldehyde at 2.3 Å, which makes it a clean reference for a protein–protein docking test: the question is not only whether AlphaFold folds each chain correctly, but whether it places them correctly relative to one another.

## Method

| Step | Detail |
|---|---|
| Prediction | AlphaFold Server (AlphaFold 3), two protein entities, model 0 of 5 |
| Reference | PDB 1NBF, chains A (USP7, residues 208–560) and D (ubiquitin) |
| Superposition | UCSF ChimeraX 1.13, `matchmaker` on USP7 only |
| Interface metric | Cα RMSD of ubiquitin after aligning on USP7 alone |

1NBF contains three USP7 copies (A, B, E) and two ubiquitin copies (C, D). The correct pairing was established by measurement rather than assumption: after aligning the prediction on chain A, chain C gave 39.1 Å and chain D gave 0.465 Å. Chain A partners chain D.

## Results

| Measurement | Atom pairs | RMSD |
|---|---|---|
| USP7 catalytic domain, pruned | 332 | **0.455 Å** |
| USP7 catalytic domain, all pairs | 347 | **0.902 Å** |
| Ubiquitin, after aligning on USP7 only | 76 Cα | **0.465 Å** |

| Confidence metric | Value |
|---|---|
| ipTM | 0.94 |
| pTM | 0.93 |
| Chain pTM | 0.92 (USP7), 0.85 (ubiquitin) |
| Minimum inter-chain PAE | 1.02 Å |
| Fraction disordered | 0.02 |
| Steric clashes | 0 |
| pLDDT range | 30.8 – 99 across 429 residues |

### Global superposition

![Global superposition](fig1_global_superposition.png)

Crystal structure in grey, prediction coloured by pLDDT.

### Interface

![Interface](fig2_interface.png)

Close-up of the ubiquitin C-terminal tail entering the active site. Catalytic triad (Cys223, His464, Asp481) shown as red sticks.

### Confidence

![pLDDT](fig3_plddt.png)

Prediction alone, coloured by pLDDT. Blue is high confidence, yellow low.

## Interpretation

**The fold is reproduced.** 0.455 Å over 332 pruned Cα pairs is within the coordinate uncertainty of the experiment itself for the ordered core.

**The interface is reproduced.** This is the stronger result. Superposition used USP7 alone, leaving ubiquitin unconstrained; it fell 0.465 Å from its crystallographic position. AlphaFold did not merely fold two chains, it docked them.

**The confidence metrics were honest.** ipTM of 0.94 predicted a reliable interface before any comparison was possible, and the measurement confirmed it. The pLDDT minimum of 30.8 falls in the terminal extensions, which is also where the two structures diverge. This is the result that matters in practice: in real work there is no crystal structure to check against, and the decision to trust a model rests on these numbers alone. Here they would have been trustworthy.

## Limitations

- **Training-data overlap.** 1NBF was released in 2003 and is almost certainly in AlphaFold's training set. This measures recall on a known structure, not prospective accuracy on a novel complex.
- **Chemical mismatch.** The crystal contains ubiquitin *aldehyde*, carrying a C-terminal warhead covalently bound to the catalytic cysteine. The prediction models unmodified ubiquitin, so deviation at the C-terminal tail partly reflects chemistry rather than prediction error.
- **Single model.** Only model 0 of the five returned was analysed.

## Reproducing this

Run in the ChimeraX command line:

```
open 1nbf
open <alphafold_model_0.cif>
hide atoms; show cartoons; hide #1/B,C,E cartoons
matchmaker #2/A to #1/A
rmsd #2/B@CA to #1/D@CA
color bfactor #2 palette alphafold; color #1 grey
```

## References

- Hu M. *et al.* (2002) Crystal structure of a UBP-family deubiquitinating enzyme in isolation and in complex with ubiquitin aldehyde. *Cell* 111:1041–1054. PDB 1NBF.
- Abramson J. *et al.* (2024) Accurate structure prediction of biomolecular interactions with AlphaFold 3. *Nature* 630:493–500.
- Meng E.C. *et al.* (2023) UCSF ChimeraX: Tools for structure building and analysis. *Protein Science* 32:e4792.

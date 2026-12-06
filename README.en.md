# Native Chemical Ligation (NCL) and Chemical Protein Synthesis: Chemoselective Ligation of Unprotected Peptide Segments, Thioester Intermediate and S-to-N Acyl Shift

- Date (Asia/Shanghai): 2026-12-06 10:11
- Field: Chemistry (synthetic protein chemistry / peptide science)
- Status: Open — formal statement, NOT proved

## 1. Background

Proteins can be produced directly by genetic translation inside a cell, or assembled in the laboratory by chemists starting from amino acids. Classical solid-phase peptide synthesis (SPPS) suits peptide segments of tens of amino acids; when the target is a full-length protein of hundreds of residues, or a homogeneous protein bearing precisely defined post-translational modifications (PTMs) such as glycosylation, phosphorylation or ubiquitination, residue-by-residue synthesis meets bottlenecks in yield, purification and solubility.

Native Chemical Ligation (NCL) follows a segment-assembly strategy: the target protein is split into peptide segments obtainable by SPPS or recombinant methods, and these unprotected segments are joined chemoselectively in solution. The two reacting partners are a peptide segment carrying a C-terminal thioester and a peptide segment with an N-terminal cysteine (Cys). In a near-neutral aqueous buffer, the thiol of the N-terminal cysteine attacks the C-terminal thioester of the other segment, first undergoing a reversible transthioesterification to form a thioester-linked intermediate; this intermediate then rearranges through an intramolecular S-to-N acyl shift (a five-membered transition state) to leave a native amide (peptide) bond at the ligation site. Because the reaction proceeds without protecting side-chain functional groups, and occurs only between the designed thioester and the N-terminal cysteine, selectivity is determined by the reactive functional groups themselves.

The ligation-desulfurization strategy developed on top of NCL can selectively desulfurize the cysteine introduced at the ligation site into alanine, removing the restriction that the ligation site must be cysteine; selenocysteine and peptidyl selenoester systems have been used for faster ligation and orthogonal combinations. Together these methods form the core toolkit of modern chemical protein synthesis and semisynthesis (such as expressed protein ligation, EPL), enabling the direct preparation of site-defined, homogeneous proteins and complex peptides carrying specific PTMs.

## 2. Open Proposition

This repository records the direction as an open proposition, not as a completed proof:

- Whether efficient, chemoselective, purifiable sequential multi-segment ligation can be achieved for longer, poorly soluble protein targets containing hydrophobic transmembrane regions or complex PTMs;
- Whether the amino-acid restriction on the ligation site can be further relaxed, while completing desulfurization/deselenization and orthogonal combinations without damaging other cysteines, disulfide bonds or sensitive modified side chains;
- Whether chemical protein synthesis can move from research-grade samples to repeatable, scalable, cost-controlled preparation processes for peptide and protein candidate drugs.

The formal statement is in Topic.lean: candidateStatement is an open goal, and theorem candidate is placed with a sorry placeholder; this does not represent a completed proof.

## 3. Key Milestones and Verified Facts

- In 1953, Theodor Wieland and coworkers observed that a valine thioester reacts with cysteine in aqueous buffer to give the valine-cysteine dipeptide through an intermediate containing the sulfur of the cysteine. This S-to-N acyl shift was a chemical precursor of the later reaction mechanism, but it did not at the time lead to a ligation method for protein synthesis.
- In 1992, Stephen Kent and Martina Schnölzer at The Scripps Research Institute introduced the concept of chemical ligation, the first practical method to covalently condense unprotected peptide segments; its feature was the formation of a non-native bond at the ligation site.
- In 1994, Philip E. Dawson, Tom W. Muir, Ian Clark-Lewis and Stephen B. H. Kent reported in Science 266(5186): 776–779, “Synthesis of proteins by native chemical ligation” (DOI: 10.1126/science.7973629, PMID: 7973629), describing native chemical ligation: an initial nucleophilic condensation forms a thioester-linked product that spontaneously rearranges to a native amide bond at the ligation site.
- Proof of concept: Kent and coworkers used two peptide segments (33 and 39 amino acids) to assemble the 72-residue human interleukin-8 (IL-8), an early demonstration that NCL could produce a full-length protein.
- Method extension: Hackeng, Griffin and Dawson (PNAS 96: 10068–10073, 1999) expanded the scope of NCL; later work combined ligation with desulfurization so that proteins without cysteine residues could also be synthesized via the NCL route.
- Application extension: NCL and its extensions have been used to synthesize complex glycopeptides/glycoproteins, site-defined ubiquitinated proteins, cyclic peptides, and homogeneous proteins with defined glycosylation, phosphorylation and other PTM patterns. Expressed protein ligation (EPL) joins recombinant protein fragments to synthetic peptide segments for semisynthesis.
- Peer recognition: Philip E. Dawson received the Vincent du Vigneaud Award of the American Peptide Society (2010), the Max Bergmann Kreis Gold Medal (2011), the Arthur C. Cope Scholar Award of the American Chemical Society (2024) and the Cathay Award of the Chinese Peptide Society (2024). Stephen B. H. Kent was at The Scripps Research Institute during the 1994 work and later served at the University of Chicago; Tom W. Muir later held positions at Princeton University and Rockefeller University.

Note: the dates, people, institutions, journal volumes and awards above are drawn from the public references listed below. This repository has not identified any Nobel Prize, Breakthrough Prize or Citation Laureate record specifically awarded to the NCL / chemical protein synthesis direction, so no such prize attribution is made. The 2022 Nobel Prize in Chemistry was awarded for click chemistry (Sharpless, Bertozzi, Meldal), which belongs to a different reaction family and should not be equated with the protein ligation methodology of NCL.

## 4. Expected Contribution, Applications and Production Process

### Expected Contribution

- Provides a protein construction route independent of genetic translation, allowing precise insertion of non-natural amino acids, isotopic labels and site-defined PTMs into sequences, to study enzyme function, protein folding and the structure-function relationship of post-translational modifications.
- Offers repeatable preparation routes for complex peptides and proteins that are hard to obtain by recombinant expression (cyclic peptides, glycopeptides, modified histones, ubiquitin chains, etc.).
- Complements SPPS, recombinant expression and expressed protein ligation, covering different length and modification needs from short peptides to semisynthetic proteins.

### Applications

- Chemistry and chemical-biology research: homogeneous proteins with PTMs, site-labeled probes, structural and functional studies of enzymes and receptors.
- Peptide and protein candidate drugs: cyclic peptides, glycopeptides, site-conjugation precursors and synthetic targets mimicking native protein folds.
- Biotechnology tools: site-specific bioconjugation, activity probes and preparation of semisynthetic protein-drug fragments.

### Production Process Notes (Laboratory and Scale-up View)

- Segment preparation: Boc or Fmoc solid-phase peptide synthesis gives the C-terminal thioester segment and the N-terminal cysteine segment; thioester segments are prepared using the appropriate safety-catch linker or chemical strategy.
- Ligation reaction: carried out in a near-neutral aqueous buffer containing a denaturant (such as urea or guanidinium chloride), with thiol additives (such as MESNa or MPAA-type reagents) catalyzing thioester exchange; sequential segment ligation can be performed stepwise or in one pot.
- Workup and modification: after ligation, selective desulfurization/deselenization, disulfide refolding, chromatographic purification and structural and purity characterization are carried out as required.
- Scale-up constraints: overall yield of long-segment synthesis decreases with the number of segments, and purification and solubility are the main process difficulties; batch-to-batch reproducibility and thioester stability require process validation.

## 5. Limits and Risks

- The original NCL requires the ligation site to be cysteine; although desulfurization can relax this, it introduces additional chemistry, posing selectivity challenges toward other cysteines, disulfide bonds and sensitive modified side chains.
- Solubility, aggregation and purification are difficult for long hydrophobic segments and transmembrane proteins, and the overall yield of sequential multi-segment ligation decreases with segment count.
- Thioester segments have limited stability during synthesis, storage and reaction; residues with large steric hindrance (such as Val, Ile, Pro) ligate more slowly.
- This direction is dominated by methodology and case-by-case synthesis; stable, low-cost, scalable industrial preparation still faces engineering and process distances. This repository does not present any research advance as a proven drug-development conclusion.

## 6. References

- Dawson P. E., Muir T. W., Clark-Lewis I., Kent S. B. H., Synthesis of proteins by native chemical ligation, Science 266(5186): 776–779 (1994): https://www.science.org/doi/10.1126/science.7973629
- Kent S. B. H., Total chemical synthesis of proteins, Chemical Society Reviews 38(2): 338–351 (2009): https://doi.org/10.1039/B700141J
- Conibear A. C. et al., Native chemical ligation in protein synthesis and semi-synthesis, Chemical Society Reviews 47(24): 9046–9068 (2018): https://doi.org/10.1039/c8cs00573g
- Review of chemoselective S-to-N acyl transfer (including the NCL mechanism, residue compatibility at the ligation site and the IL-8 synthesis background), Nature Communications 8, 15655 (2017): https://www.nature.com/articles/ncomms15655
- Review of thiolated/selenylated amino-acid building blocks extending chemical protein synthesis, Frontiers in Chemistry 9: 826764 (2022): https://www.frontiersin.org/articles/10.3389/fchem.2021.826764/full
- Review of the 6th Chemical Protein Synthesis meeting (NCL applications, ubiquitin and chromatin semisynthesis, etc.), PMC4749268: https://pmc.ncbi.nlm.nih.gov/articles/PMC4749268/
- Dawson P. E. academic and award record (Vincent du Vigneaud Award, Max Bergmann Kreis Gold Medal, Cope Scholar Award, etc.): https://en.wikipedia.org/wiki/Philip_E._Dawson

## 7. Repository Structure

- README.md: this Chinese abstract.
- README.en.md: English version aligned section by section with the Chinese text.
- Topic.lean: Lean 4 open-proposition stub (namespace NobelDaily).
- lakefile.toml: Lake project configuration, library name NobelDaily.
- lean-toolchain: specifies the Lean 4 toolchain version.
- .gitignore: ignores build artifacts and manifest files.
- CHANGELOG.md: bilingual version change log.

## 8. Honesty Boundaries

- “Likely to win an award” is a topic judgment based on public research visibility, influence and existing milestones (papers, methodology and application progress); it does not constitute a Nobel Prize prediction, nor does this repository represent original research conclusions.
- This repository is a review of public material; priority and parallel publication are not ranked or adjudicated, and no living scholar is named as a certain laureate.
- The cloud runtime has no Lean toolchain or Mathlib cache installed, so passing lake build is not guaranteed; sorry only marks an open goal and does not represent a completed proof.
- This repository does not store or commit any credentials, tokens or passwords.

## 9. License

The content of this repository is released under the Apache-2.0 license.

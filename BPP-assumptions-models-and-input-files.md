## Assumptions when using BPP
### 1. There is no recombination within a locus.

To ensure this assumption is met a good strategy is to target short (e.g., 500 to 1000 bp) genomic segments (loci).

### 2. There is free recombination between loci.

The different loci should be physically distant from one another in the genome. This ensures that recombination between them is common allowing the loci to have approximately independent histories.

### 3. All loci are characterized by neutral evolution.

Loci should be evolving neutrally, implying that their gene trees are not affected to a significant extent by natural selection

Despite this assumption, protein-coding genes appear to be useable for BPP analysis even if they show obvious evidence of purifying selection. Most proteins perform similar functions in closely related species and the main effect of purifying selection on nonsynonymous mutations is a reduction of the neutral mutation rate for the locus. Studies comparing species trees inferred using exons and using introns or noncoding DNA gave highly consistent results between the two kinds of data ([Shi and Yang, 2018](https://doi.org/10.1093/molbev/msx277)). Nevertheless, it is prudent to analyze non-coding and coding regions of the genome as separate data sets.

### 4. All loci evolve clock-like

Currently, BPP assumes a constant rate over time (the molecular clock). This a suitable assumption for analyzing closely related species with sequence divergences below ∼10%.

## MSC model

Below is a simple model of MSC depicting a species tree of three species with a gene tree of six sequences evolving inside it. The model consists of seven parameters: two <b><i>&tau;</i></b>s (**species divergence times**), and five <b><i>&theta;</i></b>s (**population size parameters**).

<img src="https://raw.githubusercontent.com/bpp/bpp-tutorial/master/figs/SpeciesTreeGeneTree.png" alt="drawing" width="480"/>

A population size parameter <i>&theta;=4N&mu;</i> is the **average proportion of different sites between two sequences sampled at random** from the population. *N* is the effective population size and &mu; is the mutation rate per site per generation.

Both &tau; and &theta; are measured by the **expected number of substitutions per site**.

In general, if there are *s* species in the species tree, the model will involve (*s*-1) species divergence times (<i>&tau;</i>s) and (*s*-1) ancestral <i>&theta;</i>s. If a species has at least two sequences at any loci, a <i>&theta;</i> for that species will be used as well. If there is one species, the model will involve one parameter only (<i>&theta;</i> for that species).

## Input files:

For all BPP analyses there are three necessary input files:

1. The **Imap file** which contains the information about the assignment of samples to species

2. The **Sequence file** that contains the aligned sequences

3. The **control file** that contains all the parameters for the analysis and the paths to input and output files
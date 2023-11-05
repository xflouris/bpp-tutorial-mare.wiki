## Imap file

The imap file consists of **two-columns and is used to assign the samples to species** (surjective mapping). In the first column of the file are the names of the samples followed by the species name they correspond to. Each sample name needs to be the same across loci. 

The **Imap file format** is as follows:
```
SampleName1  SpeciesName
SampleName2  SpeciesName
SampleName3  SpeciesName
SampleName4  SpeciesName
SampleName5  SpeciesName
.
.
```
The delimiter between `SampleName` and `SpeciesName` may be space(s), tab(s) or a mixture of the two characters. 

See the [Imap file](https://raw.githubusercontent.com/bpp/bpp-tutorial/master/data/phryno5s.Imap.txt) for the Horned Lizards.


## Sequence file

BPP takes as input a **single file containing all aligned loci of a dataset**. In this file, the alignments are arranged one after the other, in contrast to other phylogenetic software that usually concatenate them one next to the other.

The **sequence file format** is as follows:

```
[#SEQUENCES_LOCUS1] [#ALIGNMENT_SITES_LOCUS1]

SequenceNameA^SampleName1     GGAGCCAACAGAGTTTAACGTTCT...
SequenceNameB^SampleName2     GGAGCCAACAGAGTTTAACATTCT...
SequenceNameC^SampleName3     GGAGCCAACAGAGTTTAACGTTCT...
SequenceNameD^SampleName4     GGAGCCAACAGAGTTTAACGTTCT...
SequenceNameE^SampleName5     GGAGCCAACAGAGTTTAACGTTCT...
.
.

[#SEQUENCES_LOCUS2] [#ALIGNMENT_SITES_LOCUS2]

SequenceNameA^SampleName1     TCCCTTTCTCGGGCATTG...
SequenceNameB^SampleName2     TCCCTTTCTCGGGCATTG...
SequenceNameB^SampleName3     TCCCTTTCTCRGGCATTG...
SequenceNameC^SampleName4     TCCCTTTCTCGGGCATTG...
SequenceNameD^SampleName5     TCCCTTTCTCGGGCATTG...
.
.
```
The `SampleNameX` tags refer to the particular individual animals sequenced for this locus and correspond to the `SampleNameX` in the Imap file. The `SequenceNameX` labels may be codes for the particular sequence and are ignored by the program. 

Omitting sequence labels also constitutes a valid format:
```
[#SEQUENCES_LOCUS1] [#ALIGNMENT_SITES_LOCUS1]

^SampleName1     GGAGCCAACAGAGTTTAACGTTCT...
^SampleName2     GGAGCCAACAGAGTTTAACATTCT...
^SampleName3     GGAGCCAACAGAGTTTAACGTTCT...
^SampleName4     GGAGCCAACAGAGTTTAACGTTCT...
^SampleName5     GGAGCCAACAGAGTTTAACGTTCT...
.
.
```

## Control file

```bash
# Seed for the random number generator (-1 selects a random seed)
seed =  -1

# input and output files
seqfile  = baobab.reduced.A01.ctl  # sequence file (per-locus alignments)
Imapfile = baobab.6taxa.map        # assignments of samples to species
outfile  = out.baobab.A01.1.txt    # output log file
mcmcfile = mcmc.baobab.A01.1.txt   # file to log mcmc samples

# Selection of analysis type by setting options "speciesdelimitation" and "speciestree"
# A00 - estimation of parameters on fixed phylogeny
# A10 - species delimitation using a guide tree
# A01 - species tree inference
# A11 - joint species tree inference and species delimitation

# enable species delimitation (two available algorithms):
speciesdelimitation = 0             # species delimitation disabled (default)
# speciesdelimitation = 1 0 2       # species delimitation algorithm 0 finetune (e)
# speciesdelimitation = 1 1 2 0.5   # species delimitation algorithm 1 finetune (a m)

# enable species tree inference
speciestree = 1

# specification of: # of species, whitespace-separated list of species
# followed by max number of sequences for each species at a locus,
# and a starting species tree (fixed for A00 and A10)
species&tree =  6  Adig Agra Agre Amad Arub Smic
                      3    2    1    2    2    1
                   (((Agra, (Smic,Amad)),(Adig,Agre)),Arub);


  usedata = 1      #  0: do no use data (prior); 1: use sequence data
    nloci = 100    # number of data sets (alignments) in seqfile

cleandata = 0      # remove sites with ambiguity data (1:yes, 0:no)?

# species model prior (four potential priors: 0,1,2,3)
# Method A01 (species tree inference) uses speciesmodelprior = 1
# Method A10 (species delimitation with a fixed guide tree) uses either speciesmodelprior=0,1
# Method A11 (joint species delimitation and species tree inference) uses either speciesmodelprior=0,1,2,3
speciesmodelprior = 1         * 0: uniform labeled histories; 1:uniform rooted trees

# theta and gamma priors
 thetaprior = 2 0.01 e         # Inverse-Gamma(a, b) for theta
 tauprior   = 3 0.07           # Inverse-Gamma(a, b) for root tau
# equivalently, we could have used:
# thetaprior = invgamma 2 0.01 e
# tauprior   = invgamma 3 0.07
#thetaprior = gamma 3 300     # Gamma(a,b) for theta
#tauprior   = gamma 3 85      # Gamma(a,b) for root tau

# auto-tune step-length parameters during burnin (1: yes, 0: no)
# Potentially, followed by a colon and starting values (otherwise defaults are used)
finetune = 1
# finetune = 1: .01 .0001 .005 .0005 .2 .01 .01 .01  # GBtj, GBspr, theta, tau, mix, locusrate, ...

# binary flags on what to log
print = 1 0 0 0    # MCMC samples, locusrate, heredity scalars, Gene trees

# MCMC chain information
# Total chain length is: burnin + sampfreq*nsample
# First burnin samples are discarded, then we log every sampfreq-th sample
  burnin = 50000       # discard first 50000 steps
sampfreq = 5           # log sample every 5th step (after burnin)
 nsample = 100000      # number of samples to log in mcmcfile

# threads
# threads = 2          # threads = threads
  threads = 2 1 1      # threads = threads starting_core step
```

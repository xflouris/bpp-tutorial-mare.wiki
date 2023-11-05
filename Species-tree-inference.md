## Running BPP

Run two analyses in order to ensure convergence

```bash
mkdir -p A01/R1 A01/R2
cd A01/R1
bpp --cfile ../../baobap.A01.ctl
cd ../R2
bpp --cfile ../../baobap.A01.ctl
```



## Output screen

Output shown on screen is also logged in the file specified by the `outfile` option in the control file. 
See a sample [output file](https://raw.githubusercontent.com/bpp/bpp-tutorial-mare/master/data/out.txt) for the Baobap dataset.

**The first part of the output summarizes the input data**. In particular there is a short description of the data for each locus, followed by the alignments in compressed form : i.e. sites with the same likelihood according to the specified substitution model are collapsed into a single site and a weight (number of times observed) is set for each such cluster of sites.
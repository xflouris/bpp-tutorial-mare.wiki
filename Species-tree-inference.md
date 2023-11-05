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

```
Analysis started at: Sun Nov  5 18:11:58 2023
Using BPP version: 4.7.0
Command: /home/xflouris/GIT/bpp/src/bpp --cfile baobap.A01.ctl 

Seed: 1246547361 (randomly generated)

 Locus | Model | Sequences | Length | Ambiguous sites | Compressed | Base freqs 
-------+-------+-----------+--------+-----------------+------------+------------
     1 |  JC69 |        10 |    960 |              12 |         19 |      Fixed 
     2 |  JC69 |        10 |    933 |              72 |         18 |      Fixed 
     3 |  JC69 |        10 |   5945 |            4532 |        103 |      Fixed 
.
.
.
    98 |  JC69 |        10 |   1110 |             231 |         34 |      Fixed 
    99 |  JC69 |        10 |   2487 |            1310 |         65 |      Fixed 
   100 |  JC69 |        10 |   1443 |             612 |         33 |      Fixed 

COMPRESSED ALIGNMENTS

10 19 P
^Age001     TGGTCACAAT TCCTTAXXX
^Adi002     TGGTCACAAT TTTCACXXX
.
.
^Ama018     TGGTCCGTAT TCCCATXXX
^Aga002     TAXTTACTAT TCCCATXGX
905 4 3 17 1 2 1 1 2 2 1 1 3 1 6 1 3 3 3

10 18 P
^Age001     CGCGTACCTG CAACTXXX
^Adi002     CGCGTACCTG TGGGAAAC
.
.
^Ama018     CGTGTGCCTC CAGGAAAC
^Aga002     CACATACCTG CAGGAAAC
777 1 2 5 25 3 1 1 1 1 1 2 1 39 1 70 1 1

.
.
.

Per-locus sequences in data and 'species&tree' tag:
C.File | Data |                Status                | Population
-------+------+--------------------------------------+-----------
     3 |    2 | [OK]                                 | Adig      
     2 |    2 | [OK]                                 | Agra      
     1 |    1 | [OK]                                 | Agre      
     2 |    2 | [OK]                                 | Amad      
     2 |    2 | [OK]                                 | Arub      
     1 |    1 | [OK]                                 | Smic      


Initial MSC density and log-likelihood of observing data:
log-PG0 = 3929.511223   log-L0 = -484327.556732

Distributing workload to threads:
 Thread 0 : loci [ 1 -  26), Patterns/Seqs/Load : 1063 / 250 / 10630
 Thread 1 : loci [26 -  51), Patterns/Seqs/Load : 1034 / 250 / 10340
 Thread 2 : loci [51 -  76), Patterns/Seqs/Load : 1011 / 250 / 10110
 Thread 3 : loci [76 - 101), Patterns/Seqs/Load : 1007 / 250 / 10070
0:00 taken to read and process data..
Restarting timer...
```
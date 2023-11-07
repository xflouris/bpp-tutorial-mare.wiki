In this demo we will infer the parameters for the MSC-I model with the following topology using the Baobabs dataset.

![](https://github.com/xflouris/bpp-tutorial-mare/blob/main/figs/baobab-msci.png)

To create the newick format for the MSC-I model you can use the BPP `--msci-create` utility. Create a file called `baobab-msci.txt` and use the following specifications to define the MSC-I model:

```
tree (Smic,(Agre,(Adig,(Arub,(Agra,Amad)e)d)c)b)a;
hybridization d Arub, e Amad as y z tau=yes,yes phi=0.1
```

and run the `--msci-create` switch:
```bash
bpp --cfile baobab-msci.txt
```

You should obtain the following newick string:
```
(Smic, (Agre,(Adig,((z[&phi=0.100000,tau-parent=yes],Arub)y,(Agra,(Amad)z[&phi=0.900000,tau-parent=yes])e)d)c)b)a;
```


Next, we will use the following control file for the inference:

```
          seed =  -1

       seqfile = baobab.100.bppDat
      Imapfile = baobab.6taxa.spMap
       outfile = model3.out
      mcmcfile = mcmc.txt

 speciesdelimitation = 0
         speciestree = 0

   speciesmodelprior = 1  * 0: uniform LH; 1:uniform rooted trees; 2: uniformSLH; 3: uniformSRooted

  species&tree = 6  Adig Agra Agre Amad Arub Smic
                    3    2    1    2    2    1
                    (Smic, (Agre,(Adig,((z[&phi=0.200000,tau-parent=yes],Arub)y,(Agra,(Amad)z[&phi=0.800000,tau-parent=yes])e)d)c)b)a;
         phase = 0 0 0 0 0 0
                  
        sedata = 1  * 0: no data (prior); 1:seq like
         nloci = 100  * number of data sets in seqfile

     cleandata = 0    * remove sites with ambiguity data (1:yes, 0:no)?

    thetaprior = 2 0.01 e  # invgamma(a, b) for theta
      tauprior = 3 0.07    # invgamma(a, b) for root tau & Dirichlet(a) for other tau's
      phiprior = 1 1

     locusrate = 0
         clock = 1 

      finetune =  1: 0.02 0.02 0.02 0.02 0.02 0.02 0.02 0.02
         print = 1 0 0 0   * MCMC samples, locusrate, heredityscalars, Genetrees
        burnin = 50000
      sampfreq = 5
       nsample = 100000

    #  threads = 4 1 1
```

Name the control file as baobab-msci.ctl, and run BPP:
```bash
bpp --cfile baobab-msci.ctl
```


The first part of the output is similar to the [output of the A00 for the MSC model](Parameter-estimation-under-the-MSC-(Baobab-dataset)#output-screen). It also includes a table showing the parent node and daughter nodes associated with each node in the species tree, as well as information on nodes that participate in hybridization or introgression events.

```
Analysis started at: Mon Nov  6 19:44:02 2023
Using BPP version: 4.7.0
Command: /home3/tomas/GIT/bpp/src/bpp --cfile model3.ctl 

Seed: 1740659697 (randomly generated)
Species tree contains hybridization/introgression events.

Hybridization events: 1
Bidirectional introgressions: 0
Label        Node  Child1  Child2  Parent
Adig            0     N/A     N/A       8
Agra            1     N/A     N/A      11
Agre            2     N/A     N/A       7
Amad            3     N/A     N/A      12
Arub            4     N/A     N/A      10
Smic            5     N/A     N/A       6
a               6       5       7     N/A
b               7       2       8       6
c               8       0       9       7
d               9      10      11       8
y              10      13       4       9
e              11       1      12       9
z              12       3     N/A      11   [tau = 1, phi = 0.800000, prop_tau = 1, has_phi = 1]  phi_z : e -> z
z              13     N/A     N/A      10   Mirrored hybridization node [Hybrid = z (12)]   [tau = 1, phi = 0.200000, prop_tau = 0, has_phi = 0]


 Locus | Model | Sequences | Length | Ambiguous sites | Compressed | Base freqs 
-------+-------+-----------+--------+-----------------+------------+------------
     1 |  JC69 |        10 |    960 |              12 |         19 |      Fixed 
     2 |  JC69 |        10 |    933 |              72 |         18 |      Fixed 
.
.
.
```

The last two lines of the table:
```
z              12       3     N/A      11   [tau = 1, phi = 0.800000, prop_tau = 1, has_phi = 1]  phi_z : e -> z
z              13     N/A     N/A      10   Mirrored hybridization node [Hybrid = z (12)]   [tau = 1, phi = 0.200000, prop_tau = 0, has_phi = 0]
```
indicate that node `z` is a so-called "hybridization" node, and has two parents (hence listed twice), node e and y with indices 11 and 10.
Furthermore, it defines the parameter `phi_z : e -> z` ($\varphi_z$) as the proportion of genetic information in **z** originating from ancestor **e**.
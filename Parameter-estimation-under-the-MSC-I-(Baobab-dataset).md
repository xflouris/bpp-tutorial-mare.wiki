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

The next part provides a description of the values printed on screen during the MCMC run. BPP prints many values on screen which we can cluster into three categories:

    The first column is a progress indicator with the percentage of the the completed MCMC run. Negative progress means we are still in the burn-in.
    The next block of columns shows the acceptance proportions for each activated MCMC move. In our case we have seven active proposals.
    The remaining columns indicate information about the chain at that point in the run. Those are running means for three thetas and three taus, the phi parameter, the sum of gene tree log-densities, and the mean log-likelihood.

Since finetune was set to 1, BPP optimizes step-length values during burn-in, such that acceptance proportions (Pjump) are around 30%.

BPP typically does four rounds of optimization and prints on screen the Current Pjump (acceptance proportions for each enabled MCMC move at that step), Current finetune (step-length/tuning parameters at that step) and New finetune (the new optimized tuning parameter values).

```
-*- Terms index -*-

  Prgs: progress of MCMC run (negative progress means burnin)
  Gage: gene-tree age proposal
  Gspr: gene-tree SPR proposal
   th1: species tree theta proposal  (sliding window)
   thg: species tree theta proposal  (gibbs sampler)
   tau: species tree tau proposal
   mix: mixing proposal
   phi: MSCi phi parameter proposal
theta1: mean theta of node 1
theta2: mean theta of node 2
theta3: mean theta of node 4
  tau1: mean tau of node 6
  tau2: mean tau of node 7
  tau3: mean tau of node 8
  phi1: mean of phi_z : e -> z
log-PG: log-probability of gene trees (MSCi)
 log-L: mean log-L of observing data

     |       Acceptance proportions       |
Prgs | Gage Gspr  th1  thg  tau  mix  phi | theta1 theta2 theta3    tau1   tau2   tau3    phi1       log-PG          log-L
--------------------------------------------------------------------------------------------------------------------------
 -15%  0.33 0.03 0.17 1.00 0.09 0.24 0.73   0.0060 0.0052 0.0058  0.0114 0.0051 0.0049  0.6152   3488.90330  -451081.14132  1:36

                      Gage    Gspr     th1     tau     mix lrht     phi   pi qmat alfa mubr nubr mu_i nu_i brte mrte mr_i
Current Pjump:     0.33219 0.03283 0.17128 0.08761 0.24140   -  0.72824   -    -    -    -    -    -    -    -  - - 
Current finetune:  0.02000 0.02000 0.02000 0.02000 0.02000   -  0.02000   -    -    -    -    -    -    -    -  - - 
New finetune:      0.02257 0.00203 0.01082 0.00544 0.01564   -  0.08630   -    -    -    -    -    -    -    -  - - 

 -10%  0.33 0.28 0.24 1.00 0.09 0.34 0.28   0.0059 0.0053 0.0045  0.0128 0.0050 0.0049  0.7913   3514.25106  -451079.25169  3:09

                      Gage    Gspr     th1     tau     mix lrht     phi   pi qmat alfa mubr nubr mu_i nu_i brte mrte mr_i
Current Pjump:     0.33106 0.27835 0.23809 0.09497 0.34304   -  0.27924   -    -    -    -    -    -    -    -  - - 
Current finetune:  0.02257 0.00203 0.01082 0.00544 0.01564   -  0.08630   -    -    -    -    -    -    -    -  - - 
New finetune:      0.02536 0.00186 0.00834 0.00160 0.01835   -  0.07945   -    -    -    -    -    -    -    -  - - 

  -5%  0.33 0.29 0.22 1.00 0.09 0.27 0.37   0.0059 0.0054 0.0042  0.0128 0.0049 0.0048  0.6972   3530.20998  -451076.02058  4:41

                      Gage    Gspr     th1     tau     mix lrht     phi   pi qmat alfa mubr nubr mu_i nu_i brte mrte mr_i
Current Pjump:     0.33236 0.29368 0.21908 0.09359 0.27448   -  0.36932   -    -    -    -    -    -    -    -  - - 
Current finetune:  0.02536 0.00186 0.00834 0.00160 0.01835   -  0.07945   -    -    -    -    -    -    -    -  - - 
New finetune:      0.02864 0.00181 0.00586 0.00047 0.01657   -  0.10219   -    -    -    -    -    -    -    -  - - 

   0%  0.33 0.30 0.28 1.00 0.11 0.32 0.25   0.0058 0.0053 0.0044  0.0127 0.0049 0.0048  0.7393   3539.09995  -451075.53289  6:14

                      Gage    Gspr     th1     tau     mix lrht     phi   pi qmat alfa mubr nubr mu_i nu_i brte mrte mr_i
Current Pjump:     0.33020 0.29756 0.28169 0.11134 0.32016   -  0.25404   -    -    -    -    -    -    -    -  - - 
Current finetune:  0.02864 0.00181 0.00586 0.00047 0.01657   -  0.10219   -    -    -    -    -    -    -    -  - - 
New finetune:      0.03208 0.00180 0.00545 0.00016 0.01789   -  0.08457   -    -    -    -    -    -    -    -  - - 

   5%  0.33 0.30 0.30 1.00 0.31 0.29 0.32   0.0059 0.0053 0.0046  0.0129 0.0049 0.0048  0.7542   3486.84327  -451077.55639  7:45
  10%  0.33 0.30 0.30 1.00 0.31 0.29 0.32   0.0059 0.0054 0.0045  0.0129 0.0049 0.0048  0.7511   3564.01626  -451078.02889  9:16
  15%  0.33 0.30 0.30 1.00 0.31 0.29 0.31   0.0060 0.0054 0.0045  0.0130 0.0049 0.0048  0.7548   3517.70990  -451078.44984  10:47
  20%  0.33 0.30 0.30 1.00 0.31 0.29 0.31   0.0060 0.0054 0.0046  0.0129 0.0049 0.0048  0.7557   3490.34447  -451077.35747  12:18
  25%  0.33 0.30 0.30 1.00 0.31 0.29 0.31   0.0059 0.0054 0.0046  0.0129 0.0049 0.0048  0.7509   3602.72813  -451077.43202  13:50
  30%  0.33 0.30 0.30 1.00 0.31 0.29 0.31   0.0059 0.0054 0.0046  0.0129 0.0049 0.0048  0.7350   3432.03562  -451077.14178  15:22
  35%  0.33 0.30 0.30 1.00 0.31 0.29 0.31   0.0059 0.0053 0.0046  0.0129 0.0049 0.0048  0.7408   3561.99814  -451077.29796  16:54
  40%  0.33 0.30 0.30 1.00 0.31 0.29 0.31   0.0059 0.0053 0.0046  0.0129 0.0049 0.0048  0.7412   3477.84331  -451077.64278  18:24
  45%  0.33 0.30 0.31 1.00 0.31 0.29 0.31   0.0059 0.0053 0.0046  0.0129 0.0049 0.0048  0.7419   3486.80273  -451077.69558  19:54
  50%  0.33 0.30 0.31 1.00 0.31 0.29 0.31   0.0059 0.0053 0.0045  0.0129 0.0049 0.0048  0.7388   3490.16155  -451077.61576  21:24
  55%  0.33 0.30 0.31 1.00 0.31 0.29 0.32   0.0059 0.0053 0.0045  0.0129 0.0049 0.0048  0.7373   3561.85026  -451077.55938  22:53
  60%  0.33 0.30 0.31 1.00 0.31 0.29 0.32   0.0059 0.0053 0.0045  0.0129 0.0049 0.0048  0.7380   3471.39068  -451077.57292  24:22
  65%  0.33 0.30 0.31 1.00 0.31 0.29 0.31   0.0059 0.0053 0.0046  0.0129 0.0049 0.0048  0.7419   3567.61622  -451077.57735  25:52
  70%  0.33 0.30 0.31 1.00 0.31 0.29 0.31   0.0059 0.0053 0.0045  0.0129 0.0049 0.0048  0.7415   3512.21047  -451077.57208  27:22
  75%  0.33 0.30 0.31 1.00 0.31 0.29 0.32   0.0059 0.0053 0.0045  0.0129 0.0049 0.0048  0.7406   3530.11977  -451077.47915  28:51
  80%  0.33 0.30 0.31 1.00 0.31 0.29 0.32   0.0059 0.0053 0.0045  0.0129 0.0049 0.0048  0.7408   3537.81319  -451077.57156  30:21
  85%  0.33 0.30 0.31 1.00 0.31 0.29 0.32   0.0059 0.0053 0.0045  0.0129 0.0049 0.0048  0.7423   3496.64198  -451077.52301  31:50
  90%  0.33 0.30 0.31 1.00 0.30 0.29 0.32   0.0059 0.0053 0.0045  0.0129 0.0049 0.0048  0.7419   3516.19002  -451077.51560  33:20
  95%  0.33 0.30 0.31 1.00 0.30 0.29 0.32   0.0059 0.0053 0.0045  0.0129 0.0049 0.0048  0.7427   3511.66455  -451077.49108  34:50
 100%  0.33 0.30 0.31 1.00 0.30 0.29 0.32   0.0059 0.0053 0.0045  0.0129 0.0049 0.0048  0.7432   3475.75176  -451077.54794  36:19

36:19 spent in MCMC
```
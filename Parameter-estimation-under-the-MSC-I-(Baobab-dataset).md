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


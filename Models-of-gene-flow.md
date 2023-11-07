BPP implements two models of gene flow, the mutlispecies coalescent with introgression (MSC-I) and the multispecies coalescent with migration (MSC-M) model.

## Multispecies coalescent with introgression (MSC-I) model

The MSC-I model allows episodic (one-off) introgression between species or populations. At the moment only the A00 analysis is available. In other words, the user has to specify the number of introgression events, their direction, and the populations involved. The program will then estimate the parameters in the MSC-I model using MCMC. We are working on implementing MCMC moves that change the MSC-I model.
The four types of MSC-I models that are implemented are illustrated in the figure below.

![](https://github.com/xflouris/bpp-tutorial-mare/blob/main/figs/msci-models-0.png)

* In model (a), two parental species *SH* and *TH* merge to form a hybrid species *H*, at time *&tau;<sub>H</sub>*
* In model (b), there is introgression from species *RSA* to species *THC* at time &tau;<sub>H</sub> = &tau;<sub>S</sub>, with introgression probability &phi;.
* In (c), species *RSA* and *RTB* come into contact to form hybrid species *H* at time &tau;<sub>S</sub>=&tau;<sub>H</sub>=&tau;<sub>T</sub>, which evolves into species *C*, while the two parent species become *A* and *B*.
* In (d), bidirectional introgression occurs between species *RXA* and *RYB* at time &tau;<sub>X</sub> = &tau;<sub>Y</sub>, with introgression probabilities &phi;<sub>X</sub> and &phi;<sub>Y</sub>.

The MSC-I model involves three types of parameters: the **species divergence or hybridization times** (&tau;s), the **population size** parameters (&theta;s), and the **introgression probabilities** (&phi;s).

The following illustration shows an example of an MSC-I model with one embedded gene tree.

![](https://github.com/xflouris/bpp-tutorial-mare/blob/main/figs/msci-example.png)

![](https://github.com/xflouris/bpp-tutorial-mare/blob/main/figs/msci-mscm.png)
# A Structured SIR model

The population model specification is the most important input to a PhyDyn analysis. Before setting up the parameters for a MCMC BEAST2 analysis, it is recommended to define and test the population model Ordinary Differential Equations (ODEs) beforehand in order to identify conceptual and specification errors  eg. errors related to PhyDyn's syntax.

## The Model

As running example, let’s consider a two-deme SIR model where _S_ denotes the number of hosts that are susceptible, and _I0_ and _I1_ denote early and chronic infection stages, respectively. Upon infection, hosts enter the state _I0_ of average duration _1/γ0_ and transmit infection at a rate _β1_. Infected hosts in _I0_ progress to state _I1_ of average duration _1/γ1_ with transmission rate _β1_. The natural birth rate for _S_ is _b_. The equations that describe the system are as follows:

![SIR2 model](images/sir2Equations.png)

The birth (F), migration (G) and death matrices for this model are:

![SIR2 model](images/sir2Matrix.png)

## PhyDyn: PopModelODE and TrajectoryOut classes

In PhyDyn, population models are specified using the `PopModelOD` class. A `PopModelODE` object is usually associated to a `STreeLikelihoodODE` object which can then be used as part of a full BEAST2 analysis as, for example, a tree prior. However, since (at least for now) we only want test our specification, we will use the `TrajectoryOut` class. 


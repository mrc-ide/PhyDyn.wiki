# Seasonal human Influenza: An extended SIR model

In this example we model a single season of Influenza A virus (IAV) H3N2 and apply it to 102 HA-1 sequences collected between 2004 and 2005 in New York state. Our model builds on a simple susceptible-infected-recovered (SIR) model which accounts for importations of lineages from a global reservoir of IAV.

A typical SIR model has the following form:

![SIR model](images/SIR.png)

where _I(t)_ is the number of infected and infectious hosts, _β_ is the per-capita transmission rate, _S(t)_ is the number of hosts susceptible to infection, _R(t)_ the number of hosts that have been infected and are now immune to this particular seasonal variant and _N(t)_ denotes the total population size.

Our extended SIR model has two demes: _I_, corresponding to the IAV lineages circulating in New York, and _N_<sub>r</sub>, denoting the effective population size of the global IAV reservoir. The global reservoir is modelled as a constant-size coalescent process whereas transmission (and death) in _I_ follow the standard SIR model: new infections within New York state are generated at the rate _βI(t)S(t)/N_ and deaths from the pool of infected are proportional to <em>&gamma;</em>.

Births within the global reservoir do not vary through time and depend on the effective population size in that deme. Births balance deaths in the reservoir population, both with rates <em>&gamma;</em>_N(t)_<sub>r</sub>. Migration between the reservoir and New York is symmetric, with rate <em>&eta;</em>_I(t)_.

The resulting set of matrix equations for the model are:

![Influenza model matrix](images/fluMatrix.png)

The reproduction number _R_<sub>0</sub> for this model is defined by <em>&beta; / &gamma;  </em>

![Influenza model equations](images/fluEquations.png)




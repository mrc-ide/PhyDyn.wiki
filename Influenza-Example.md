# Seasonal human Influenza: An extended SIR model

In this example we model a single season of Influenza A virus (IAV) H3N2 and apply it 102 HA-1 sequences collected between 2004 and 2005 in New York state. Our model builds on a simple susceptible-infected-recovered (SIR) model which accounts for importations of lineages from a global reservoir of IAV.

A typical SIR model has the following form:

![SIR model](images/SIR.png)

where _I(t)_ is the number of infected and infectious hosts, _S(t)_ is the number of hosts susceptible to infection, _R(t)_ the number of hosts that have been infected and are now immune to this particular seasonal variant and _N(t)_ denotes the total population size.

_β_ is the per-capita transmission rate,

![Influenza model matrix](images/fluMatrix.png)

![Influenza model equations](images/fluEquations.png)




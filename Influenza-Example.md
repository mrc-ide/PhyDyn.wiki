# Seasonal human Influenza: An extended SIR model

In this example we model a single season of Influenza A virus (IAV) H3N2 and apply it to 102 HA-1 sequences collected between 2004 and 2005 in New York state. Our model builds on a simple susceptible-infected-recovered (SIR) model which accounts for importations of lineages from a global reservoir of IAV.

A typical SIR model has the following form:

![SIR model](images/SIR.png)

where _I(t)_ is the number of infected and infectious hosts, _β_ is the per-capita transmission rate, _S(t)_ is the number of hosts susceptible to infection, _R(t)_ the number of hosts that have been infected and are now immune to this particular seasonal variant and _N(t)_ denotes the total population size.

Our extended SIR model has two demes: _I_, corresponding to the IAV lineages circulating in New York, and _N_<sub>r</sub>, denoting the effective population size of the global IAV reservoir. The global reservoir is modelled as a constant-size coalescent process whereas transmission (and death) in _I_ follow the standard SIR model: new infections within New York state are generated at the rate _βI(t)S(t)/N_ and deaths from the pool of infected are proportional to <em>&gamma;</em>.

Births within the global reservoir do not vary through time and depend on the effective population size in that deme. Births balance deaths in the reservoir population, both with rates <em>&gamma;</em>_N(t)_<sub>r</sub>. Migration between the reservoir and New York is symmetric, with rate <em>&eta;</em>_I(t)_.

The resulting set of matrix equations for the model are:

![Influenza model matrix](images/fluMatrix.png)

The reproduction number _R_<sub>0</sub> for this model is defined by <em>&beta; / &gamma;  </em>. We introduce _R_<sub>0</sub> and re-write the equations accordingly. The final equations look as follows:

![Influenza model equations](images/fluEquations.png)

Note that the introduction of the global reservoir do not effect the dynamics of _I(t)_ over time: migrations between the reservoir and New York are balanced.

The population model described above can be described as a `PopModelODE` PhyDyn/BEAST2 object:

````xml
<model spec='PopModelODE' id='flumodel' evaluator="compiled"
	 popParams='@initValues' modelParams='@rates'>
  <definition spec="Definition"> N = S + I + R </definition>	
  <definition spec='Definition' >
    foi = if (t > 2004.75) then R0*gamma*S/N else gamma 
  </definition>		
  <matrixeq spec='MatrixEquation' type="birth"  origin="I" destination="I"> 
    foi * I  </matrixeq> 	
  <matrixeq spec='MatrixEquation' type="death" origin="I">
    gamma*I  </matrixeq> 	
  <matrixeq spec='MatrixEquation' type="nondeme" origin="S">
    if (t > 2004.75) then -foi*I
    else 0.0 
  </matrixeq>	
  <matrixeq spec='MatrixEquation' type="nondeme" origin="R">
     if (t > 2004.75) then gamma * I
     else 0.0
  </matrixeq>
  <matrixeq spec='MatrixEquation' type="birth"  origin="src" destination="src"> 
    gamma * src  </matrixeq> 	
  <matrixeq spec='MatrixEquation' type="death" origin="src">
    gamma * src  </matrixeq> 	
  <matrixeq spec='MatrixEquation' type="migration"  origin="src" destination="I"> 
    eta * I  </matrixeq> 	
  <matrixeq spec='MatrixEquation' type="migration"  origin="I" destination="src"> 
   eta * I
  </matrixeq> 
</model>
````
Note that we have adapted our formulae to reflect the 2014-2015 flu season dates, beginning on September 2014 (t=2014.75). We assume a constant size coalescent process before the 2014-15 flu season, with the extended SIR model kicking off on t = 2014.75.

The PhyDyn population model is completed with the following:

````xml
<rates spec="ModelParameters" id='rates'>	
  <param spec='ParamValue' names='gamma' values='@gamma'/>
  <param spec='ParamValue' names='R0' values='@R0'/>
  <param spec='ParamValue' names='eta' values='@eta'/>
</rates>

<trajparams id='initValues' spec='TrajectoryParameters' method="classicrk" 
	integrationSteps="500" t0="2000.0"  >
  <initialValue spec="ParamValue" names='R' values='0.0'  />
  <initialValue spec="ParamValue" names='I' values='@initI0'  />
  <initialValue spec="ParamValue" names='S' values='@initS0'  />
  <initialValue spec="ParamValue" names='src' values='@srcSize'  />
</trajparams>
````

We sample the migration rate `eta`, recovery rate `gamma` and reproduction number `R0` , as well as the initial values for the number of infected and susceptible, and the total population size of the global reservoir `srcSize`. Note that an informative prior is used for the recovery rate, which increases identifiability of other parameters. The priors used are:

* Migration rate <em>&eta;</em> (event per year): lognormal (log mean=1.38, log sd=1).
* Recovery rate <em>&gamma;</em> (event per year): lognormal (log mean=4.8, log sd=0.25).
* Reproduction number _R_<sub>0</sub>: lognormal (log mean=0, log sd=1).
* Reservoir size _N_<sub>r</sub>: lognormal (log mean=9.2, log sd=1).
* Initial number of infected in September 2004: lognormal (log mean=0, log sd=1).
* Initial number of susceptible in September 2004: lognormal (log mean=9.2, log sd=1).

A complete BEAST2 xml implementing this example can be found at
[ PhyDyn/examples/influenza/nyFluSeason.xml ]( https://github.com/mrc-ide/PhyDyn/blob/master/examples/influenza/nyFluSeason.xml ).

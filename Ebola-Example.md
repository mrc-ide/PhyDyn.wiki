# Ebola: a super-spreading SEIR model

In this example we define a SEIR super-spreading model for Ebola and apply it to phylogenies estimated by Dudas et.al. from whole genome sequences collected during the 2014-2015 Western African epidemic. 

A typical SEIR model  has the following form:

![SEIR model](images/SEIR.png)

where γ₀ is the rate at which infected hosts progress from an uninfectious exposed state (E) to an infectious state (I), and γ₁ is the rate at which infectious hosts die or recover. In a typical mass-action model, the per-capita transmission rate _β(t)_ is a function directly proportional to _S/(S+E+I+R)_. Instead we:

* define _β(t)_ as a linear function _at+b_, mainly to demonstrate the flexibility of the framework and package.
* model super-spreading by introducing two infectious compartments I<sub>l</sub> (low risk) and I<sub>h</sub>  (high risk), with per-capita transmission rates  _β(t)_ and _τβ(t)_ respectively, and transmission risk ratio _τ > 1_. 

The (Ebola) SEIR super-spreading model has the following form:

![Ebola SEIR model](images/ebolaSEIR.png)

where p<sub>h</sub> specifies the fraction of the exposed/infectious flow that goes (from E) to I<sub>h</sub>, with the remainder going to I<sub>l</sub>.
Note that the parametric description of _β(t)_ allows us to dispense with the specifications of _S(t)_ and _R(t)_.

The corresponding death (μ), birth (F) and migration (G) matrices are:

![Ebola SEIR matrices](images/ebolaMatrix.png)

The population model above can be easily specified as a `PopModelODE` PhyDyn/BEAST object:

````xml
<model spec='PopModelODE' id='seirmodel'
       popParams='@initValues' modelParams='@rates'>
  <definition spec='Definition'> beta = max(0.0, a*t + b) </definition>
  <matrixeq spec='MatrixEquation' type="migration" origin="E" destination="Il">
    gamma0*E*(1-p_h)  </matrixeq> 		
  <matrixeq spec='MatrixEquation' type="migration" origin="E" destination="Ih">
    gamma0*E*p_h </matrixeq> 		
  <matrixeq spec='MatrixEquation' type="birth"  origin="Il" destination="E">
    beta*Il </matrixeq> 	
  <matrixeq spec='MatrixEquation' type="birth"  origin="Ih" destination="E"> 
    beta*Ih*tau </matrixeq> 
  <matrixeq spec='MatrixEquation' type="death" origin="Il">
    gamma1*Il </matrixeq> 	
  <matrixeq spec='MatrixEquation' type="death" origin="Ih">
    gamma1*Ih </matrixeq> 			
  <matrixeq spec='MatrixEquation' type="nondeme" origin="R"> 
    gamma1*(Il + Ih) </matrixeq>
</model>
````

We apply the SEIR super-spreading model to one of the Ebola virus phylogenies estimated from data collected during the 2014-2015 epidemic in Western Africa (Dudas et.al.). 
The resulting XML Beast/PhyDyn analysis file  can be found [here](https://github.com/mrc-ide/PhyDyn/blob/master/examples/ebola/ebolaSEIRhet.xml).
The PhyDyn population model presented above is completed with the following:

````xml
<rates spec="ModelParameters" id='rates'>	
  <param spec='ParamValue' names='gamma0' values='32.01754'/>
  <param spec='ParamValue' names='gamma1' values='73.0'/>
  <param spec='ParamValue' names='p_h' values='0.20'/>
  <param spec='ParamValue' names='a' values='@a'/>
  <param spec='ParamValue' names='b' values='@b'/>
  <param spec='ParamValue' names='tau' values='@tau'/>
</rates>
<trajparams id='initValues' spec='TrajectoryParameters' method="classicrk" 
	    integrationSteps="1000" t0="-0.001" >
  <initialValue spec="ParamValue" names='E' values='@initI0'  />
  <initialValue spec="ParamValue" names='Il' values='1.0'  />
  <initialValue spec="ParamValue" names='Ih' values='1.0'  />
  <initialValue spec="ParamValue" names='R' values='0.0'  />
</trajparams>	
````

The analysis:
* assumes incubation and infectiousness periods of 11.4 and 5 days respectively, and fixes p<sub>h</sub> at 20%.
* estimates: the slope _a_ and intercept _b_ of  _β(t)_, the transmission risk ratio _tau_, and the initial number of infected E. 
* uses a fixed tree. The tree was taken from one of the phylogenies estimated by Dudas and downsampled to 400 tips, with node annotations corresponding to time/dates in years.
* does not include Date or Type traits: deme information is extracted directly from the taxa names while dates are taken from the newick tree newick annotations.
* does not have a `t1` parameter; this means that t1 is set to the height of the tree.



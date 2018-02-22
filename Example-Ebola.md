In this example we present a modified SEIR model for Ebola and apply it to phylogenies estimated by Dudas et.al. for the 2014-2015 Western African epidemic. We extend the typical SEIR model to allow for super-spreading and model the per-capita transmission rate as a linear function in order to show the framework and package flexibility.

A typical SEIR model  has the following form:

![SEIR model](images/SEIR.png)

where γ₀ is the rate at which infected hosts progress from an uninfectious exposed state (E) to an infectious state (I), and γ₁ is the rate at which infectious hosts die or recover. In a typical mass-action model, the per-capita transmission rate _β(t)_ is a function directly proportional to _S/(S+E+I+R)_. For our Ebola SEIR model we:

* Define _β(t)_ as a linear function _at+b_, mainly to demonstrate the flexibility of the framework and package.
* Model super-spreading by introducing two infectious compartments Iₗ (low risk) and Iₕ  (high risk), with per-capita transmission rates  _β(t)_ and _τβ(t)_ respectively, and trasmission risk ratio _τ > 1_. 

The (Ebola) SEIR super-spreading model has the following form:

![Ebola SEIR model](images/ebolaSEIR.png)

where pₕ specifies the fraction from E to Iₕ, with the ramainder going to Iₗ.
Note that the parametric description of _β(t)_ allows us to dispense with the specifications of _S(t)_ and _R(t)_.

The corresponing death (μ), birth (F) and migration (G) matrices are:

![Ebola SEIR matrices](images/ebolaMatrix.png)

The model above can be easily specified as a `PopModelODE` PhyDyn/BEAST object:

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

The complete XML Beast file can be found [here](https://github.com/mrc-ide/PhyDyn/blob/master/examples/ebola/ebolaSEIRhet.xml)

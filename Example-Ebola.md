In this example we present a modified SEIR model for Ebola and apply it to phylogenies estimated by Dudas et.al. for the 2014-2015 Western African epidemic. We extend the typical SEIR model to allow for super-spreading and model the per-capita transmission rate as a linear function in order to show the framework and package flexibility.

A typical SEIR model  has the following form:

![SEIR model](images/SEIR.png)

where γ0 is the rate at which infected hosts progress from an uninfectious exposed state (E) to an infectious state (I), and γ1 is the rate atwhich infectious hosts die of recover. In a typical mass-action model, the per-capita transmission rate β is a function directly proportional to _S/(S+E+I+R)_. We extend/modify the SEIR model in the following way:
* Define _β_ as a linear function _at+b_, mailny to demontrate the flexibility of the framework and package.
* Model super-spreading by replacing the infectious state I with.
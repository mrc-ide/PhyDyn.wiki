# The Island Population Model

The island population model is characterised by constant population sizes, and constant birth and migration rates. The island model takes as input the effective population sizes (Ne) of each deme and the rates of migration with demes. The birth (F) and migration (G) rates array components are defined by the following formulas.

![Island Model Equations](https://github.com/mrc-ide/PhyDyn/blob/master/latex/islandFormulas.png)

The value of <i>x<sub>F</sub></i> does not affect the value of the structured tree likelihood.

A PhyDyn XML island model takes as input:
* <code>demes</code>: Deme names

````xml
<model spec='PopModelIsland' id='<ID>' demes="<ID>+"
   Ne = "<DOUBLE>+" migRates="<DOUBLE>+" xF="100"
   t0="<DOUBLE>" t1="<DOUBLE>" >
</model>
````
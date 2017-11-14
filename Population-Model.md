# PhyDyn: Population Model Specification

## Population Model as ODEs

A PhyDyn ODE population model (spec='PopModelODE') is made of the following components:
* Population dynamics specification, made of:
  * A set of definitions (spec='Definition') 
  * A set of matrix equations (spec='MatrixEquation').
* A model parameters component (attribute 'modelParams', spec='ModelParameters').
* A trajectory parameters component (attribute 'trajParams', spec='TrajectoryParameters')

The general structure is:

````xml
<model spec='PopModelODE' id="modelid"  popParams="@initialValues" modelParams="@rates" evaluator="compiled">   
  <definition spec="Definition"> ..... </definition>  
  ...
  <matrixeq spec='MatrixEquation' ......  </matrixeq>  
  ...
  <popParams spec="ModelParameters" ...> ... </popParams>
  <modelParams spec="TrajectoryParameters" ...> ... </modelParams>
 </model>
````

or, using idrefs:

````xml
<model spec='PopModelODE' id="modelid"  evaluator='compiled'>   
  <definition spec="Definition"> ..... </definition>  
  <matrixeq spec='MatrixEquation' ......  </matrixeq>        
</model>
<popParams spec="ModelParameters" id='rates'> ... </popParams>   
<modelParams spec='TrajectoryParameters' id='initialValues'  ... > ... </modelParams>
````


### Definitions and Matrix equations


PhyDyn deals with deterministic, compartmental models of population dynamics specified by a set of Ordinary Differential Equations (ODEs). In such models, the host population is divided into different compartments or groups depending on the host's state. Our framework classifies the model compartments or groups  into two types: demes (e.g. infected hosts) and non-demes (eg susceptible, recovered), and decomposes the initial set of ODEs (the population dynamics) into the following matrices:
* An `m x m` matrix F(t)  that specifies the birth rate of new lineages in the population at time t, where m corresponds to the number of deme groups.
* An `m x m` matrix G(t) that specifies the rates at with migrations or transition between states occur at time t.
* A time-dependant m-vector of deme death rates.

Let's consider a two-deme model where S denotes the number of hosts that are susceptible, and I1 and I2 denote early and chronic infection stages, respectively. Upon infection, hosts enter the state I1 of average duration 1/γ1 and transmit infection at a rate β1.Infected hosts in I1 progress to state I2 of average duration 1/γ2 with transmission rate β2. There is no birth or natural mortality. The equations that describe the system are as follows:

![System Equations](https://github.com/mrc-ide/PhyDyn/blob/master/images/formulas.png)

The birth (F) and migration (G), death and natural-birth rate matrices for this model are:

![Matrix Equations](https://github.com/mrc-ide/PhyDyn/blob/master/images/formulas2.png)

The F, G and death matrices are specified by `MatrixEquation` entries. There are three types of matrix equation entries:
* Birth matrix (F) entries:
````
<matrixeq spec='MatrixEquation' type="birth" origin="DEME" destination="DEME"> AExp </matrixeq>   
````
* Migration matrix (G) entries:
````
<matrixeq spec='MatrixEquation' type="migration" origin="DEME" destination="DEME"> AExp </matrixeq> 
````
* Death vector entries:
````
<matrixeq spec='MatrixEquation' type="death" origin="DEME"> AExp </matrixeq>
````
* Non-deme dynamics are specified by:
````
<matrixeq spec='MatrixEquation' type="nondeme" origin="NONDEME"> AExp </matrixeq>  
````
where DEME and NONDEME correspond to identifiers (`IDENT`) denoting deme and non-deme population groups, and `AExp` corresponds to the class of mathematical expressions defined in the next section. 

Matrix and vector entries that are left unspecified are set to zero. Note that deme and non-deme identifiers do not need to be declared separately; their presence in the matrix equations constitutes a declaration. Furthermore, it is possible to introduce intermediate expressions denoted by special variables defined (and declared) by the `Definition` component:
````
<definition spec="Definition"> IDENT = AExp </definition>  
````
Definitions are always evaluated first, in the order they were declared, followed by the evaluation of the matrix equation entries.


The above example model can be specified as follows:

````xml
<model spec='PopModelODE' id="twodeme"  popParams="@initialValues" modelParams="@rates" evaluator="compiled">   
  <definition spec="Definition"> N = S + I1 + I2 </definition>  
  <matrixeq spec='MatrixEquation' type="birth" origin="I1" destination="I1"> beta1*I1*S/N  </matrixeq>        
  <matrixeq spec='MatrixEquation' type="birth" origin="I2" destination="I1"> beta2*I2*S/N </matrixeq>
  <matrixeq spec='MatrixEquation' type="migration" origin="I1" destination="I2"> gamma1*I1</matrixeq> 
  <matrixeq spec='MatrixEquation' type="death" origin="I1"> gamma1*I1 </matrixeq>
  <matrixeq spec='MatrixEquation' type="death" origin="I2"> gamma2*I2 </matrixeq>
  <matrixeq spec='MatrixEquation' type="nondeme" origin="S">  
    b*S - (beta1*I1+ beta2*I2)*S/N  
  </matrixeq>   
 </model>
````

### Mathematical Expressions

The population model ODE syntax allows the user to define and use complex mathematical expressions such as  polynomials and trigonometric functions, as well the use of time variables and mathematical constants. The syntax of valid mathematical expressions is:
````
Exp ::= '(' Exp ')' | '-' EXP | 'not' Exp
      | 'if' Exp 'then' Exp 'else' Exp
      | Exp AOp Exp | Exp CmpOp Exp | Exp BOp Exp 
      | FUN1 '(' Exp ')' | FUN2 '(' Exp ',' Exp ')'
      | IDENT | INT | FLOAT | SPECIAL_IDENT | SPECIAL_CONST
````
where:
* `AOp` corresponds to the classical arithmetical operators.
````
  AOp ::= '*' | '/' | '+' | '-' | '^'
````
* `CmpOp` corresponds to arithmetical comparison operators.
````
  CmpOp ::= '>' | '>=' | '==' | '!>' | '!>=' 
````
Due to XML parsing constraints, the symbols used for less-than and less-or equal are `!>` and `!>=`, respectively.
* `Bop` corresponds to boolean operators.
````
  Bop ::= 'and' | 'or'
````
* `FUN1` and `FUN2` correspond to the following unary and binary mathematical functions:
````
FUN1 ::= 'exp' | 'log' | 'sqrt' | 'sin' | 'cos' | 'abs' | 'floor' | 'ceil'
FUN2 ::= 'min' | 'max' | 'mod'
````
* User-defined identifiers `IDENT` must start with letter, followed by a combination of digits and letters. Only deme/non-deme names, identifiers defined in a `Definition` component and parameter names declared in the `ModelParameters' component can be used.
* PhyDyn provides a set of special identifiers and constants:
  * Time constants `T0` and `T1` mapped to the values specified by the trajectory parameters.
  * Time variable `t` taking values from `T0` to `T1`
  * Mathematical constants `PI` and `E`.

Boolean values are represented by (double) numbers. Boolean operators (not,and,or) will interpret 0 as FALSE and any non-zero value as TRUE. The `not` operator will return 1.0 if TRUE.


### Model and Trajectory Parameters

A population model is instantiated by providing initial values to the population variables (e.g. S,I1,I2) and assigning values to the free variables in the ODE expressions (e.g. rates beta1, beta2, gamma1, gamma2). 
​
The `ModelParameters` component maps identifier names (usually rates) to values:
````
<rates spec="ModelParameters" id='MPID'>       
 <param spec='ParamValue' names='IDENT ...' values='DOUBLE ...’></param>
 ...
</rates>
````
It is possible to declare and define multiple parameters in a single entry:
````
<param spec='ParamValue' names='beta1 beta2' values='0.001 0.0001’></param>
````
However, it's not possible to define multiple parameters if one of the values corresponds to a Beast parameter (an idref):
````
<param spec='ParamValue' names='gamma1'  values='@migRate'></param>
````
Parameter values will remain constant during the execution of the population model dynamics.

The main goal of the population model specification is to compute a population trajectory (Y values) and its associated F and G matrices (as a function of time). The population trajectory is calculated by solving a set of ODEs given a set of initial conditions. This information os provided by the `TrajectoryParameters` component:
````
<popParams spec='TrajectoryParameters' id='TPID'  method="ODE_METHOD" 
   t0='DOUBLE_0' t1='DOUBLE_1' ...>
 <initialValue spec="ParamValue" names='IDENT ...'  values='DOUBLE ...' />        
 ...
</popParmas>
````
where:
* `t0='DOUBLE_0'`: The starting time of the population trajectory `t0` is set to `DOUBLE_0'
* `t1='DOUBLE_1'`: the end time of the population trajectory is set to `DOUBLE_1'. t1 can be left unspecified if the model is associated to a STreeLikelihoodODE component; if that's the case the likelihood function will set it to the corresponding tree height (see STreeLikelihoodODE).
* `IDENT` corresponds to deme/non-deme names.
* `DOUBLE` is the double-number assigned to the corresponding deme/non-deme at time `t0`.
* The trajectory can be calculated using fixed and adaptive step solvers:
````
  ODE_METHOD ::= FIXED | ADAPTIVE
       FIXED ::= 'midpoint' | 'classicrk' | 'gill'
    ADAPTIVE ::= 'adams-bashforth' | 'adams-moulton' | 'higham-hall' 
````
  * Fixed solvers require the extra parameter `integrationSteps=INT` eg 
    `method='classicrk' integrationSteps='1001'` will set the step size to (t1-t0)/1000.
  * Adaptive step solvers require extra parameters `order`, `atol` and `rtol` denoting order, and absolute and relative tolerances.
````
    method='higham-hall' rTol="0.01" aTol="1.0e-4" order="3" 
````


The following completes the example above:

````xml
<rates spec="ModelParameters" id='rates'>       
 <param spec='ParamValue' names='beta1 beta2' values='0.001 0.0001’></param>
 <param spec='ParamValue' names='gamma1'  values='@migRate'></param>
 <param spec='ParamValue' names='gamma2'  values=‘0.1111'></param>
</rates>
<pop spec='TrajectoryParameters' id=“initialValues"  method="classicrk" integrationSteps="1001" 
      rTol="0.01" aTol="1.0e-4" order="3" t0="-0.1">
 <initialValue spec="ParamValue" names='I1'  values='@initI1' />        
 <initialValue spec="ParamValue" names='I2 S' values=‘1  999.0'/>
</pop>
````
​
The implementation makes it possible to sample on both population initial values (in this example, I1 via initI1) and  model parameters (gamma1 via migrate).



## The TrajectoryOut class: checking your model
​
It is a good idea to test the syntax and behaviour of a population model before using it in a MCMC run. The TrajectoryOut class saves a full trajectory to a csv file:
​
````xml
         <run spec='TrajectoryOut' model='@twodeme' file="trajSIR3.csv">   </run>
````

[SIR3](https://github.com/mrc-ide/PhyDyn/tree/master/examples/SIR3) contains the input xml files and generated trajectory output corresponding to a similar three-deme running example.
The trajectory plotted after running the [SIR3example.xml](https://github.com/mrc-ide/PhyDyn/blob/master/examples/SIR3/SIR3example.xml) file is:

![SIR3 trajectory](https://github.com/mrc-ide/PhyDyn/blob/master/examples/SIR3/trajSIR3.csv.png)

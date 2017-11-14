# The TrajectoryOut class: Trajectory generation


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
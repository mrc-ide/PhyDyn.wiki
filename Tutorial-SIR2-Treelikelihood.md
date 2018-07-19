# XML Generation: Generating XML for the STreeLikelihoodODE class

The goal of these tutorials is to introduce, step-by-step, PhyDyn's (BEAST2) components, analyses and tools. The tutorial sequence also suggests a work-flow, which starts with the definition and execution (test) of the population model; the final output of this initial step is an XML `PopModelODE` specification that, when plugged to a `TrajectoryOutput` object, generates a trajectory time-series. The next step is to introduce phylogenetic trees and compute their likelihood with respect to a population model trajectory using `STreeLikelihoodODE` class.

## Phylogenetic trees for our two-deme SIR model


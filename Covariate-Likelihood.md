# The CovariateLikelihood component

The `CovariateLikelihood` class calculates the log-likelihood of a set of data points (a time series) given a population model. It determines (and adds) the log-likelihood of each data point given a parameterised distribution assigned to all points.

% explain

A Covariate Likelihood element is made of the following components:
* `popmodel`: A  `PopModelODE` element, usually a reference to the population model used by the `STreeLikelihood` component used in the PhyDyn analysis.
* `data` : A `String` made of rows and columns of data in table format, where the first column must correspond to `time` and the socnd to the covariate value of interest.
* `covariate-expression`: A mathematical expression used to calculate the covariate value of interest. 
* One of the following,
  * `covariate-distribution` : The parametric distribution used to calculate the log-likelihood of each data point.
  * `distribution-expression` : A mathematical expression describing the log-density function of the covariate distribution - in case the distribution is not available

The Covariate Likelihood is usually used in conjunction with PhyDyn's tree likelihood component. L

````xml
<distribution id="seir.seroprevalencelh.t" spec="phydyn.covariate.CovariateLikelihood" popmodel='@seirmodel' >
	<covariate-expression> (infections / popSize)*100 </covariate-expression>
	<covariate-distribution spec="phydyn.covariate.distribution.Normal"  mean="sp" sigma="sigma"/>  
    <data>
        time,sp, sigma, popSize
        2020.412, 6.3, 0.45, 1500000
        2020.6, 6.5, 0.6, 150000
    </data>
</distribution>
````


## The data

## Covariate Expression

The expression, whose syntax is identical to the follows the same rules (syntax) used to write the matrix equations should be written in terms of the variables used by the population model

## The Covariate Distribution

## The Covariate Distribution Expression

## Common errors

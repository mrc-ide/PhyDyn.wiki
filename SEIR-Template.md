# SEIR Template

PhyDyn v1.3.6 packs a subtemplate (Phydyn SEIR) that generates xml code that replicates the Phydyn Weifang analysis (weifang-sarscov2/beast/seir.xml)

You need BEAST version 2.6 or higher in order to install Phydyn v1.3.6.

The following steps explain how to set the same parameters used in seir.xml.

## Sequences

BEAST must be able to extract the dates from the sequence names. Phydyn needs every sequence name to by suffixed by '"<deme-name> (exog and Il in our example). I have the following format:
<code>
Guangdong/20SF201/2020_2020.06010928962_exog
</code>
- Import the sequence file with File->Import_Alignment option from the main menu.
- Click on the Tip_Dates tab and select the use_tip_dates check-box.
- Click on the Auto-configure button and select the appropiate format to extract the date. In my case I used: Split on character '_' and take group 2.

## Substitution and Clock model and select the Use_tip_dates checkbox.

Click on the Site_Model tab and set the following:
- Gamma Category Count: 4
- Substitution model : HKY (from the drop-down menu)

Click on the Clock Model tab. Leave Strict_Clock unchanged but set:
- Clock.rate : 0.002

## Starting tree

BEAST starts the analysis with a random tree. The default population size used is 1.0 but the current analysis uses 0.01. You can change this value from Beauti:

- Click on the View option from the main menu and select Show_starting_tree panel.
- Change Pop Size from 1.0 to  0.01.

## Priors

## The PhyDyn tree prior: STreeLikelihoodODE


# pdutils: PhyDyn Utilities

pdutils is a set of utility programs designed to help users with the creation of PhyDyn population models and analyses. 
pdutils is provided as a jar file available from the /jars directory in the PhyDyn [repository](https://github.com/mrc-ide/PhyDyn).


PhyDyn utilities can be accessed by running the jar file with suitable arguments:
```
> java -jar phydynutils<version>.jar <pdu-arguments>
```

pdutils is work in progress. The following functionality is available.

## Code Generation Tools

### Translation of PhyDyn population models to R models.

`phydynutils` can be used to extract a PopModelODE object from a PhyDyn analysis file and generate the correspoing phydynR or Odin R model file.


`<pdu-arguments>`  ::=  `generate-command`  `<xml-file>` `<output-r-file>` <br>
`<generate-command>` ::= `generate_phydynr` |  `generate_odin`


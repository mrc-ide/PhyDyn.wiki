# pdutils: PhyDyn Utilities

pdutils is a set of utility programs designed to help users with the creation of PhyDyn population models and analyses. 
pdutils is provided as a jar file available from the /jars directory in the PhyDyn [repository](https://github.com/mrc-ide/PhyDyn).


PhyDyn utilities can be accessed by running the jar file with suitable arguments:
```
> java -jar <pdutils-jar> <pdu-command> <pdu-arguments>
```

pdutils is work in progress. The following functionality is available.

## Code Generation Tools

### Translation of PhyDyn population models to R models.

`phydynutils` can be used to extract a PopModelODE object from a PhyDyn analysis file and generate the correspoing phydynR or Odin R model file.

* `<command> ::= generate-phydynr` <br>
Generates a phydynR from a xml file containing the PhyDyn analysis.

```
> java -jar generate-phydynr <xml-file> <phydynr-file>
```

* `<command> ::= generate-odin` <br>
Generates a odin R file from a xml file containing the PhyDyn analysis.

```
> java -jar generate-phydynr <xml-file> <phydynr-file>
```




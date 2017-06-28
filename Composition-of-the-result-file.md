The result of a simulation is recorded in a text file at the given location in the input file. If using the GUI the default location of the result file is the same as of the parameter file with the same name only the extention is different.

**The result file consists of two main parts**: The textual description of the examined **Petri net** and the **simulation parameters with the calculated results**.

The **Petri net** description lists first the places with all of their properties, afther that the transitions will follow with all of their properties depending on their subtype. The memory policy pairs are only listed if the pair isn't using the default _enabling memory_ option.

The **simulation parameters** part lists all of the simulation parameters depending on the simulation method type. The significant and listed places are written independently. (For detailed description of listed and significant places see: [XML parameter file](https://github.com/molnaran/tipeness/wiki/Defining-the-XML-parameter-file) or [Graphical user interface](https://github.com/molnaran/tipeness/wiki/Using-the-graphical-user-interface))

For example a simulation parameter section describing the M/M/1 queue (using the Kendall notation) looks like this: 

![MM1results](https://github.com/molnaran/tipeness/blob/master/docs/imgs/mm1resultsimulaitonparams.PNG)
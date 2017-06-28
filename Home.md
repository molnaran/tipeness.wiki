# TiPeNeSS: A Timed Petri Net Simulator Software with Generally Distributed Firing Delays

TiPeNeSS is a event-driven simulator which supports the simulation of timed Petri nets containing transitions with arbitrary chosen distribution of firing delays. The main purpose of the simulator is to model a system with arbitrary complexity in a TPN model, measuring the most important characteristics of it, and to support the system development process. In order to model complex processes precisely, memory policies are implemented for transition pairs.

Currently, TiPeNeSS supports the following types of investigations:

* Transient simulation (using the replication/deletion method)
* Steady state simulation (using either the replication/deletion or the batch means method)
* Stability analysis (using the stability analysis method)

The input of the software (the Petri net and the simulation parameters) is defined either with the help of the graphical user interface which is a prerequisite for creating complex models, or in an XML file which allows us to generate results in batch mode.

To use the GUI you only have to run the provided Tipeness.jar without additional parameters. However if you wish to use the software in console mode you have to provide the name of the XML parameter file. For example you can use the following command in Windows: _java -jar Tipeness.jar [nameOfTheParameterfile].xml_

The following guide helps with the definition of the XML input file:

[Guide for defining the XML  parameter file](https://github.com/molnaran/tipeness/wiki/Defining-the-XML-parameter-file)

The next guide summarizes the design using the graphical user interface:

[Using the graphical user interface](https://github.com/molnaran/tipeness/wiki/Using-the-graphical-user-interface)

Using one of the previously mentioned input modes the software simulates the behaviour of the defined Petri net while measuring the user defined significant model parameters. After reaching the user defined accuracy the simulation terminates and the results are collected in a result file. A sort summary concerning the result file can be found here:

[Composition of the result file](https://github.com/molnaran/tipeness/wiki/Composition-of-the-result-file)

As additional help the software comes with some example parameter file definitions which can be found in the models folder.

If you have any questions about the software feel free to contact me at _molnar@inf.uni-sopron.hu_.

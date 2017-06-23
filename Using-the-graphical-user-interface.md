Using the graphical user interface is the recommended way of defining any advanced model. The GUI prevents the common human mistakes which appear when using the XML approach, most mistakes which is in contrast with the Petri net formalism is checked at every new definition. The numerical paramter values are always checked wether they are appropriate in the current context. Furthermore the designed model is represented in graphical format that helps in making out the relationships between the elements.

When starting the software in GUI mode the following window greets the user.

![Basic Gui](https://github.com/molnaran/tipeness/blob/master/docs/imgs/basic_gui.png)

The menubar at the top of the window provides two submenus: _File_ and _Simulation_. The first is responsible for the basic operations: create a new model with the _new_ command, opening an existing model with the _open_ command, saving the current model with the _save_ command and finally exiting the program with the _exit_ command.

Just bellow the menu bar is the toolbar witch helps with the creation of the desired Petri net. The function buttons on the toolbar from left to right help with:
* ![Move burron img](https://github.com/molnaran/tipeness/blob/master/src/main/resources/img/move.gif){:height="36px";} selecting, moving elements and inserting breakpoints in edges
* ![place button](https://github.com/molnaran/tipeness/blob/master/src/main/resources/img/place.gif) creating places
* ![immed button](https://github.com/molnaran/tipeness/blob/master/src/main/resources/img/immed_transition.gif) creating immediate transitions
* ![exp button](https://github.com/molnaran/tipeness/blob/master/src/main/resources/img/exp_transition.gif) creating exponentially distributed transitions
* ![norm button](https://github.com/molnaran/tipeness/blob/master/src/main/resources/img/norm_transition.gif) creating normally distributed transitions
* ![gamma button](https://github.com/molnaran/tipeness/blob/master/src/main/resources/img/gamma_transition.gif) creating gamma distributed transitions
* ![ioedge button](https://github.com/molnaran/tipeness/blob/master/src/main/resources/img/io_edge.gif) creating input/output edges (depending the starting element)
* ![inhib button](https://github.com/molnaran/tipeness/blob/master/src/main/resources/img/inhib_edge.gif) creating inhibitor edges (is only successfull if starting from a place)
Using the graphical user interface is the recommended way of defining any advanced model. The GUI prevents the common human mistakes which appear when using the XML approach, most mistakes which is in contrast with the Petri net formalism is checked at every new definition. The numerical paramter values are always checked wether they are appropriate in the current context. Furthermore the designed model is represented in graphical format that helps in making out the relationships between the elements.

When starting the software in GUI mode the following window greets the user.

![Basic Gui](https://github.com/molnaran/tipeness/blob/master/docs/imgs/basic_gui.png)

The menubar at the top of the window provides two menus: _File_ and _Simulation_. The first is responsible for the basic operations: create a new model with the _new_ command, opening an existing model with the _open_ command, saving the current model with the _save_ command and finally exiting the program with the _exit_ command. The second menu is responsible for the simulation process: the first submenu is called _simulation options_ which is used for configuring the simulation. After choosing this menu the following dialog window will appear:

![simulation options](https://github.com/molnaran/tipeness/blob/master/docs/imgs/simulation_options.png)

 The main configuration properties are:
Minimal sample size which is used to define a minimum number of required samples for the estimation of the significant parameters (obviously only natural numbers will be accepted). Maximal relaive error is used to define the desired maximal relative error which determines the accuracy of the estimates (the lower the value the higher the accuracy). Confidence level is unsurprisingly used to define the confidence level for the interval estimation. Warmup length is for defining the length of the warm-up period, the data gathered during this intervall will not be used in the estimation process. Result file location uses a browse function to determine the path of the result file. At the top of the dialog window is a drop-down menu which is used for choosing the simulation method: stability analysis, batch means and replication/deletion method. Depending on the chosen method additional configuration becomes avialable.

If you choose the stability analysis or batch means method a batch length option will appear which is used to set the batch length.

However if you choose the replication/deletion method instead of the batch length the terminating time option will appear which determines the length of the replications.

In case of the replication/deletion and batch means method we can specify "significant" and "listed" places this is done by the appearing lists. To change between the list you only have to click on the desired tab. Significant places will be used in the measurement of estimation accuracy while the listed places will only be used in the estimation of the required parameters. To add places to the chosen list you only have to select from the available places and press the add button. To remove from selected list you only have to chose the places to be removed and press the remove button. 

A place appearing in the _Sign. Average Tokennumber_ is a significant place where we estimate the average number of tokens when steady state simulation is run, and we measure the accuracy of the estimation. This list appears both in the batch means and replication/deletion method selection.

The _Sign. Average Diff. Tokennumber_ is a batch means only list which specifies significant places where we estimate the average difference of tokens between consecutive batches, and we measure the accuracy of the estimation.

The _Sign. Tokennumber_ list only appears in the replication deletion method and it lists places where we estimate the number of tokens at the and of a transient simulation run, and we measure the accuracy of the estimation.

All of the _Sign._ lists have "listed" alternatives (at the appropriate methods) which appear without the _Sign._ prefix (_Average Tokennumber_, _Average Diff. Tokennumber_, _Tokennumber_). The only difference is that at these "listed" places we don't measure the accuracy of the estimation.

Just below the menu bar is the toolbar witch helps with the creation of the Petri net to be examined. The function buttons on the toolbar from left to right help with:
* selecting, moving elements and inserting breakpoints in edges
* creating places
* creating immediate transitions
* creating exponentially distributed transitions
* creating normally distributed transitions
* creating gamma distributed transitions
* creating input/output edges (depending the starting element)
* creating inhibitor edges (is only successfull if starting from a place)
The result of a simulation is recorded in a text file at the given location in the input file. If using the GUI the default location of the result file is the same as of the parameter file with the same name only the extention is different.

The result file consists of two main parts: The textual description of the examined Petri net and the simulation parameters with the calculated results.

The Petri net description looks something like this:

`PETRI NET:`

`Places:`

`Placename: server`

`Tokennumber: 0`

`---------------------------------`
`Placename: buffer`
`Tokennumber: 0`
`---------------------------------`
`Placename: serveridle`
`Tokennumber: 1`
`---------------------------------`
`Placename: served`
`Tokennumber: 0`
`---------------------------------`

`Transitions:`

`Transition name: movetoserver`
`Transition type: ImmediateTransition`
`Input places:`
`buffer, 1`
`serveridle, 1`
`Inhibitor places:`
`Output places:`
`server, 1`
`Used memory policies after firing:`
`Priority: 1.0`
`Weight: 1.0`
`---------------------------------`

`Transition name: servedemand`
`Transition type: ExponentialTransition`
`Input places:`
`server, 1`
`Inhibitor places:`
`Output places:`
`served, 1`
`serveridle, 1`
`Used memory policies after firing:`
`Servertype: exclusive`
`---------------------------------------------`
`Transition name: arrive`
`Transition type: ExponentialTransition`
`Input places:`
`Inhibitor places:`
`Output places:`
`buffer, 1`
`Used memory policies after firing:`
`Servertype: exclusive`
`---------------------------------------------`
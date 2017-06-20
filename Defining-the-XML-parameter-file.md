Defining a whole Petri net without the TiPeNeSS GUI is usually not recommended because of the sheer number of possible human errors. It is recommended to create the base model with the TiPeNeSS GUI. The XML parameter file run in console mode can be used to set up batch runs, for example generating models with different running parameters.

As the name suggests the parameter file is defined using XML. To best illustrate the basic parameter file structure we will take the M/M/1 queue as a simple model. The model name is written in Kendall notation and it represents a system having a single server, where arrivals are determined by a Poisson process and job service times have an exponential distribution.






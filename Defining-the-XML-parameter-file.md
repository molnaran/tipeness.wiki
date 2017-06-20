Defining a whole Petri net without the TiPeNeSS GUI is usually not recommended because of the sheer number of possible human errors. It is recommended to create the base model with the TiPeNeSS GUI. The XML parameter file run in console mode can be used to set up batch runs, for example generating models with different running parameters.

As the name suggests the parameter file is defined using XML. To best illustrate the basic parameter file structure we will take the M/M/1 queue as a simple model. The model name is written in Kendall notation and it represents a system having a single server, where arrivals are determined by a Poisson process and job service times have an exponential distribution. The following figure shows this model.![M/M/1 model](https://github.com/molnaran/tipeness/blob/master/docs/imgs/mm1.PNG)



The parameter file contains a root tag called _<pertinet>_ and it is a mandatory tag. As child tags we can define the Petri net elements (places, transitions, the connections between them and the token numbers at each palce) and the simulation parameters.

First let's take a look at the Petri net elements. A place is defined using the _<place>_ tag. This node has one mandatory child node: the name of the place which has to be a unique name. The second, optional child element is the _<token>_ which represents the initial token number, if this element is omitted the default 0 value is used. Let's take the _buffer_ place in our example, it is defined as follows:

``` 
    <place>
        <name>buffer</name>
        <token>0</token>
    </place>
```
   

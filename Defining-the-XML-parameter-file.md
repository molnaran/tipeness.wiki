Defining a whole Petri net without the TiPeNeSS GUI is usually not recommended because of the sheer number of possible human errors. It is recommended to create the base model with the TiPeNeSS GUI. The XML parameter file run in console mode can be used to set up batch runs, for example generating models with different running parameters.

As the name suggests the parameter file is defined using XML. To best illustrate the basic parameter file structure we will take the M/M/1 queue as a simple model. The model name is written in Kendall notation and it represents a system having a single server, where arrivals are determined by a Poisson process and job service times have an exponential distribution. The following figure shows this model.![M/M/1 model](https://github.com/molnaran/tipeness/blob/master/docs/imgs/mm1.PNG)



The parameter file contains a root tag called _<pertinet>_ and it is a mandatory tag. As child tags we can define the Petri net elements (places, transitions, the connections between them and the token numbers at each palce) and the simulation parameters.

## Defining the Petri net
### Place
First let's take a look at the Petri net elements. A place is defined using the _<place>_ tag. This node has one mandatory child node: the name of the place which has to be a unique name. The second, optional child element is the _<token>_ which represents the initial token number, if this element is omitted the default 0 value is used. Let's take the _buffer_ place in our example, it is defined as follows:

``` 
    <place>
        <name>buffer</name>
        <token>0</token>
    </place>
```
### Transitions
Defining a transition is a more complicated matter as the transition definition also contains the relations between the transition and the connected places. Defining a transition starts with _<xtransition>_ tag where x corresponds with the appropriate distribution. For example in case of a transition with normal distribution firing delay the tag will be <normaltransition>. Currently the following transition types are supported: immediate, deterministic, exponential, normal and gamma which are created using `<immedtransition>`, `<dettransition>`, `<exptransition>`, `<normaltransition>` and `<gammatransition>` respectively. Depending on the type of the transition several different mandatory and optional properties must or can be given, but the unique name property is mandatory at every transition which is defined the same way as show at the definition of places. The relationships between transition and places can be defined as follows. Input places (arc going from place to transition) are defined with the `<inplace>`tag which has two additional child tags `<name>` which corresponds to an already existing place and an `<arc>` tag which denotes the arc weight (the given value must be a natural number). Defining an output place (arc going from transition to place) is done by the `<outplace>` tag. Output places have the same child nodes as input places. Finally inhibitor places can be given with the `<inhibitor>` tag which has the same child element as the previous two relationship types.

**Immediate transition**s have two additional optional child elements: priority and weight denoted with `<priority>` and `<weight>` tags respectively. The priority tag determines the firing order in case of conflicting immediate transitions, the higher the value the higher the priority. The weight value is used to order firing weight to immediate transitions being in conflict in a marking. Both of these properties must have a positive real value. If these options are omitted the default value of 1 will be used. As an example let's loo at the _movetoserver_ immediate transition:
```
    <immedtransition>
        <name>movetoserver</name>
        <inplace>
            <name>serveridle</name>
            <arc>1</arc>
        </inplace>
        <inplace>
            <name>buffer</name>
            <arc>1</arc>
        </inplace>
        <outplace>
            <name>server</name>
            <arc>1</arc>
        </outplace>
        <priority>1.0</priority>
        <weight>1.0</weight>
    </immedtransition>
```
**Deterministic transition**s have one child node: the delay which is given by the `<delay>` tag. The given delay has to be a positive real number.

**Exponentially distributed transition**s have two sub-tags:
`<delay>` and `<servertype>`. The first is mandatory and denotes the mean delay of the transition, while the second is optional and defines whether the firing rate depends on the enabling degree or not ('infinite' or 'exclusive' server approach, respectively). The following snippet defines the _servedemand_ in our example:
```
    <exptransition>
        <name>servedemand</name>
        <servertype>infinite</servertype>
        <delay>5.0</delay>
        <inplace>
            <name>server</name>
            <arc>1</arc>
        </inplace>
        <outplace>
            <name>serveridle</name>
            <arc>1</arc>
        </outplace>
        <outplace>
            <name>served</name>
            <arc>1</arc>
        </outplace>
    </exptransition>
```
**Normally distributed transition**s have two sub-tags: `<mean>` and `<variance>`, these properties defines the two necessary parameters for a normal distribution. The value of mean have to be a non-negative real number while the variance must take on a positive real number. If these values are omitted then the standard normal distribution will be used. 

**Gamma distributed transition**s have also two sub-tags: `<shape>` and `<rate>` which define the gamma distribution with the given shape and rate parameters. If omitted then the shape and rate parameters will use the default 1 value.

## Defining the memory policies
The memory policy option helps to fine tune the behaviour of delayed transitions based on the current marking. The property defines three basic options:
* Resampling: At each and every firing, all transitions of the TPN are discarded, and new values of timers will be generated.
* Enabling memory: At each firing, the timers of all transitions that are disabled are restarted, while the timers of transitions that are not disabled hold their present value.
* Age memory: At each firing, the timers of all transitions hold their present values.

To make even more detailed modelling possible memory policies can be defined for transition pairs instead of just single transitions. At every transition we can define a list with transition-memory policy pairs. After the transition in question fires, every transition in the list is treated as defined in the appropriate. Let's have a look at an example.

![Memory Policy Example](https://github.com/molnaran/tipeness/blob/master/docs/imgs/memorypolicyexample.PNG)

As you can see in the previous figure we have two transitions. For the sake of the example let's say that in case of _disablingaction_ firing we want to reset the timer of the _deterministicaction_ transition. The XML configuration for these transitions are as follows:
```
    <dettransition>
        <name>deterministicaction</name>
        <outplace>
            <name>place1</name>
            <arc>1</arc>
        </outplace>
        <delay>10.0</delay>
    </dettransition>
    <exptransition>
        <name>disablingaction</name>
        <memory>
            <name>deterministicaction</name>
            <policy>resampling</policy>
        </memory>
        <outplace>
            <name>place0</name>
            <arc>1</arc>
        </outplace>
        <delay>1.0</delay>
    </exptransition>
```
As you can see the `<memory>` tag is used to define one memory policy pair. The `<name>` sub-tag is used to reference an existing delayed transition (excluding exponentially distributed transitions). The `<policy>` sub-tag is used to define the desired memory policy.

## Setting up the simulation
Besides the Petri net the simulation configuration is also done in this parameter file. As starting point we define the `<system>` tag as the direct child tag of the `<petrinet>` tag. Depending on the chosen simulation method several simulation properties can be set, but first let's take a look at the common properties. (Note: All of the simulation configuration properties are child elements of the `<system>` tag.)

The `<confidencelevel>` mandatory tag is surprisingly used to define the confidence level. The `<maxrelerror>` mandatory  element is used to define the desired maximal relative error which determines the accuracy of the estimates (the lower the value the higher the accuracy). The `<warmuplength>` optional tag is for defining the length of the warm-up period, if omitted the length will be set to 0. The `<minsamplesize>` optional element is used to define a minimum number of required samples for the estimation, if omitted it will be set to 30. `<outfilepath>` optional tag is used to define the path of the result file if omitted the result file name will be the same as the parameter file name with _txt_ extension, the path in turn will be set to the same folder as the run _Tipeness.jar_. The `<method>` mandatory  tag is used to define the simulation method. The method can be set to _analysis_, _batchmean_ and _repdel_ which represent the stability analysis, batch means method and replication/deletion method respectively.

In case of stability analysis and batch means method an additional element is required: `<batch>` which determines the batch length.

If the replication/deletion method is used the required element is the `<terminatingtime>` which determines the length of the replications.

In case of the replication/deletion and batch means method we can specify "significant" and "listed" places. Significant places will be used in the measurement of estimation accuracy while the listed places will only be used in the estimation of the required parameters. To be more specific a place wrapped in `<avgtoken>` tag is a significant place where we estimate the average number of tokens when steady state simulation is run, and we measure the accuracy of the estimation.

The `<token>` is a replication/deletion method only tag which specifies a significant place where we estimate the number of tokens at the and of a transient simulation run, and we measure the accuracy of the estimation.

The `<difftoken>` is a batch means method only tag which specifies a significant place where we estimate the average difference of tokens between consecutive batches, and we measure the accuracy of the estimation.

The "listed" places are defined analogously with the following tags: `<listavgtoken>`, `<listtoken>`, `<listdifftoken>`, the only difference is that at these places we don't measure the accuracy of the estimation.
RAMSES offers a set of API functions which are mainly divided into three categories:

* Initialization and management API:
* Interaction API:
* Topology API:

All the API functions are visible to the programmer by including the `ABM.h` header file. The `abmcc` compiler transparently adds inclusion directories to let the standard `gcc` compiler see both the header and the static library to be linked.



## Initialization and management API

```c
    void Setup(unsigned int agentc, init_f agent_init, unsigned int regionc, init_f region_init);
```
_Setup_ function must be called at the very beginning of the simulation to initialize platoform's engine. Once native internal structures have been set up, the function will invoke the two callback function pointers passed as arguments, _agent_init_ and _region_init_. Those callbacks need to be defined and implemented by the user on the application's side in order to initialize agents and regions state from the model's perspective. Callback signature must be comliapent with the following one: 
`typedef void *(*init_f)(unsigned int id);` The _agentc_ and _regionc_ parameters are used to notify the simulation engine how many agents and regions, respectively, have to be handled.

```c
    void InitialPosition(unsigned int region);
```
_InitialPosition_ allows to indicate to simulation engine in which cell the current agent will start from, specified by the _region_ parameter. This function is intended to be called within the agent's initialization callback. Note that its invocation is mandatory, therefore each agent has to have an initial region. Internally, the simulation engine maintain a vector of positions that must be initialized with a valid value, otherwise it will ignore whichever agent that has not set up during the bootstrap. An "invalid" agent is returned by the [_GetAgentState_](#GetAgentState) API simply as a _NULL_ value.

```c
    void StartSimulation(unsigned short int n_threads);
```
Once _Setup_ returns, the platform is ready to run. To start model simulation the user can invoke _StartSimulation_ providing the number of logical threads to employ through the *n_threads* agrument. Simulation is now online and the engine starts to deliver events to application model, by calling user defined functions in charge to handle them. See [Interaction API](#Interaction API).

```c
    void *GetAgentState(unsigned int agent_id);
```
It provides access to agent's state. Given the agent's identification number *agent_id* , previsouly passed to user side during bootstrap (see [agent_init](agent_init)), *GetAgentState* queries internal simulation structure to retrieve the pointer to the agent's state. In case this agent was not properly initialized (i.e. it has no initial region), the function will return a *NULL* value.

```c
    void *GetRegionState(unsigned int region_id);
```
Analogously to *GetAgentState*, the *GetRegionState* functions returns the region's state pointer, provided the identification number *region_id* of seeked region.


## Interaction API

Interaction APIs allow to schedule a new simulation event. Each event represent a simple interaction among agents or between agent and the environment. As hinted the environment is partitioned into regions, which host the simulation logic. Event handling is resolved by a user-defined functrion which embodies the model's logic. Therefore, once an event has been registered by the simulation engine, it will be subsequently thrown as the simulation time reaches the one provided by the *time* parameter, by the invocation of the relative user-defined callback. To different event's type map specific interaction functions. They are provided during the event registration through the *interaction_f* or *update_f* function pointer parameters. The callback pointer must be compliant with one of the following signatures, acordingly to the specific event's type:
* `typedef void (*interaction_f)(unsigned int a, unsigned int b, simtime_t now, void *args, size_t size)`
* `typedef void (*update_f)(unsigned int r, simtime_t now, void *args, size_t size)`


```c
    void Move(unsigned int agent, unsigned int destination, simtime_t time);
```
*Move* API allows to notify the simulation engine the agent *agent* wants to perform a movement action towards the new region *destination* scheduled at the virtual time indicated by the *time* parameter.

```c
    void AgentInteraction(unsigned int agent_a, unsigned int agent_b, simtime_t time, interaction_f agent_interaction, void *args, size_t size);
```
It allows to register a new interaction event between two specific agents, namely *agent_a* and *agent_b*. As expected, the platform will not perform any particular check to verify that agents can actually interact together; this belongs to the model's logic, instead. The engaged agents resolve thier actions via the relative *interaction_f* function pointer. Callback is an interation function that must have the follwing signature: `typedef void (*interaction_f)(unsigned int a, unsigned int b, simtime_t now, void *args, size_t size)`. The event can carry custom data usefull in the future handling. In particular, the *agent_interaction* function will be called by the simulation platform by passing it an optional payload held by the *args* parameter, which is a generic memory pointer, of *size* bytes.

```c
    void EnvironmentInteraction(unsigned int agent, unsigned int region, simtime_t time, interaction_f environment_interaction, void *args, size_t size);
```
This is the most common API. It allows to schedule a generic interaction between one agent *agent* and the cell *region* that actually host it at the time the event rises up. As the other APIs the *time* parameter specifies the logical time at which the event is scheduled to. 

```c
    void EnvironmentUpdate(unsigned int region, simtime_t time, update_f environment_update, void *args, size_t size);
```
The *EnvironmentUpdate* allows to schedule idle events to update the environment's state. Unlike the previous, this event does not represent an interaction, therefore *EnvironmentUpdate* takes as callback a pointer to a *update_f* function's type in *environment_update* parameter; this must have the following signature: `typedef void (*update_f)(unsigned int r, simtime_t now, void *args, size_t size)` Analogously to the previous APIs, also *EnvironmentUpdate* allows to pass to the future event a custom payload held by the *args* paramenter of *size* bytes.


## Topology API

```c
    void SetupGraph(const char *filename);
```

* `TOPOLOGY_HEXAGON`
* `TOPOLOGY_SQUARE`
* `TOPOLOGY_MESH`
* `TOPOLOGY_BIDRING`
* `TOPOLOGY_RING`
* `TOPOLOGY_STAR`
* `TOPOLOGY_GRAPH`

```c
    unsigned int FindRegion(int topology);
```
It returns a random destination region, adiacent to the current agent's position, towards which the current agent can move. The region is computed accordingly to the specific given environment's *topology*. Since the engine ensures that the move is "physically" legal, with repsect to the current topology, the function is not inteded to return other than the id of the possible target region.

```c
    unsigned int GetTargetRegion(unsigned int region_id, unsigned int direction);
```
Conversely to *FindRegion*, *GetTargetRegion* allows the application to specify the direction towards which the agent wants to move. In particular, given a starting region *region* and the heading *direction*, it computes the identification number of the target adiacent region, if any. If no region is reachable, i.e. the agent is on one of the environment's boundaries, *GetTargetRegion* returns a negative number, hence the UINT_MAX value.

```c
    int GetNeighbours(unsigned int **neighbours);
```
Agent could have the need to known whether other agents are present near them and who are they. *GetTargetRegion* allows to retrieve one agent's buddies actually hosted in the same region of the caller agent. The function takes a pointer to an array of unsigned integer, namely *neighbours*, in which the function stores mates identification numbers, and returns how many agents the current region hosts.
RAMSES offers a set of API functions which are mainly divided into three categories:

* Initialization and management API:
* Interaction API:
* Topology API:

All the API functions are visible to the programmer by including the `ABM.h` header file. The `abmcc` compiler transparently adds inclusion directories to let the standard `gcc` compiler see both the header and the static library to be linked.



## Initialization and management API

    void Setup(unsigned int agentc, init_f agent_init, unsigned int regionc, init_f region_init);

`typedef void *(*init_f)(unsigned int id);`

    void InitialPosition(unsigned int region);

    void StartSimulation(unsigned short int n_threads);

    void *GetAgentState(unsigned int agent_id);

    void *GetRegionState(unsigned int region_id);



## Interaction API

    void Move(unsigned int agent, unsigned int destination, simtime_t time);

    void AgentInteraction(unsigned int agent_a, unsigned int agent_b, simtime_t time, interaction_f agent_interaction, void *args, size_t size);

`typedef void (*interaction_f)(unsigned int a, unsigned int b, simtime_t now, void *args, size_t size);`

    void EnvironmentInteraction(unsigned int agent, unsigned int region, simtime_t time, interaction_f environment_interaction, void *args, size_t size);

    void EnvironmentUpdate(unsigned int region, simtime_t time, update_f environment_update, void *args, size_t size);

`typedef void (*update_f)(unsigned int r, simtime_t now, void *args, size_t size);`

## Topology API

    void SetupGraph(const char *filename);

* `TOPOLOGY_HEXAGON`
* `TOPOLOGY_SQUARE`
* `TOPOLOGY_MESH`
* `TOPOLOGY_BIDRING`
* `TOPOLOGY_RING`
* `TOPOLOGY_STAR`
* `TOPOLOGY_GRAPH`


    unsigned int FindRegion(int topology);

    unsigned int GetTargetRegion(unsigned int region_id, unsigned int direction);

    int GetNeighbours(unsigned int **neighbours);
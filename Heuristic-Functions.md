## Algorithm Heuristic Functions

The A* implementation that was used in this algorithm relied on a set of **heuristic functions** that determined a partial schedule's _cost function_; this cost function represents the lower bound of the finishing time of a partial schedule. 

The lower bound is calculated by finding the maximum of all three heuristic functions to set an underestimate of the potential lower bound. 

`costFunction = maximum{maxDRT, maxBL, maxIdleTime}`

---

### 1. Bottom Level

This function is based on tasks that have already been scheduled. The bottom level cost encapsulates the longest path in the task graph for the current partial schedule. It uses the critical path of the next node to be scheduled. This way, the lower bound can be determined by the longest path to the schedule without communication cost. 

> f<sub>BL</sub>(s) = max<sub>n∈partialSchedule</sub>{t<sub>s</sub>(n) + bl<sub>w</sub>(n)}

where t<sub>s</sub>(n) is the starting time of node _n_ that is the newest node being scheduled.

### 2. Data Ready Time

This function acknowledges the potential nodes that are left to be scheduled. Taking the newest scheduled node, it iterates through all the nodes that are eligible to be scheduled, denoted by a list named _free_. Nodes are placed into _free_ only if they either have no parents, or all their parents have already been scheduled (and therefore all of their dependencies are satisfied). 

With each node in _free_, this function finds the earliest time that it is able to be scheduled without breaching any dependencies. This is the earliest time that the node is able to be scheduled, also called the earliest data ready time, and can be denoted by:

> t<sub>dr</sub>(n)

The cost function of DRT is calculated by this data ready time and the addition of the bottom level (the critical path) of that free node. After all nodes have been iterated from _free_, the maximum data ready time is taken as a representation of the lower bound for the start time of any task.

> f<sub>DRT</sub>(s) = max<sub>n∈free</sub>{t<sub>dr</sub>(n) + bl<sub>w</sub>(n)}


### 3. Idle Time

Now that both cases of already scheduled nodes and potential nodes to be scheduled have been taken into account with the other two functions, the Idle Time cost function is used to compare situations where nodes that have been scheduled in a processor are **not** back-to-back (i.e, there gaps/idle times within the processor).

In this case, we can use the combined weights of all nodes in the graph in addition to its current idle time, and divide it with the number of processors to estimate the final schedule length. While this may be accurate at times, notr that this can only be quite close if there is good load balancing (where communication costs are low or the number of edges is small).

This idle time cost function is denoted by the equation below:

> f<sub>idle-time</sub>(s) = ((sum of weights of all nodes) + (total idle time present in the partial schedule)) / (number of processors)

---

Using these three heuristic functions, the maximum of these values are taken in order to obtain an _underestimate_ of the finishing scheduling time. The priority queue will be sorted in accordance with each partial schedule's cost functions, as explained in the [Algorithms](https://github.com/Dinith1/SE306.Project1/wiki/A*-Implementation-Algorithm) section of the wiki.

> costFunction<sub>partialSchedule</sub>(s) = max{f<sub>BL</sub>(s), f<sub>DRT</sub>(s), f<sub>idle-time</sub>(s)}
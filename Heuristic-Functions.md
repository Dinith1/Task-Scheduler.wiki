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

This function acknowledges the potential nodes that are left to be scheduled.


### 3. Idle Time
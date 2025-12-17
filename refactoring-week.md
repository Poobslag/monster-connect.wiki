# Refactoring backlog
* Our [Tarjan logic](https://github.com/Poobslag/monster-connect/blob/af8e43e78eadf13c5763685681ca2a98f86e9f56/project/src/main/nurikabe/fast/chokepoint_map.gd) uses a recursive algorithm, but it may be more efficient if we can unroll the recursion.
* SolverGroupMap uses a different filter function than SolverChokepointMap (one takes a value, the other takes a vector))
* Revisit our how Solver / SolverDemo handle logging to match the generator's approach
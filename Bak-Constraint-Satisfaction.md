# What is a constraint satisfaction problem?

# Constraint Satisfaction Problems

EUROPA is based on translating a planning problem into a graph of constraints and variables. Solving a planning problem thus borrows heavily from methods of solving constraint satisfaction problems, and leverages algorithms for using constraints to propagate consequences of changes to variables in order to detect inconsistencies and improve search.

A Constraint Satisfaction problem consists of a set of *Variables*.  For example:

- speed = `[10`](`1)` i.e. the variable speed has a value in the range from 1 to 10.
- distance = `[100`](`40)` i.e. the variable distance has a value in the range from 1 40 to 100.
- time = `[inf`](`0)` i.e. the variable time has a value in the range from 0 to infinity.
- location1 = `[25`](`20)` i.e. the variable location1 has a value in the range 20 to 25.
- location2 = `[200`](`80)` i.e. the variable location2 has a value in the range 80 200.

and a set of *Constraints*:

- *C0*: speed == distance`/` time
- *C1*: location1 + distance == location2

A *Solution* to a *constraint satisfaction problem (CSP)* is a value for each variable such that all constraints are satisfied. For example, the following is a solution to the above *CSP*:

- speed=10; distance=70; time=700; location1=25; location2=95.

In this problem, note that no solution is possible which contains the value 0 for *time*. Such a value would make constraint *C0* inconsistent. Constraints can be *propagated* to remove values from the domain of variable that cannot participate in a solution to the *CSP*. The principal solution techniques available for solving a *CSP* are:

- *Heuristic Search* to select a value for each variable from the remaining values in its domain.
- *Propagation* to prune infeasible values to reduce backtracking, and to detect a dead-end where no further refinement of the variables is a solution.

Solving a *CSP* is NP-Hard (i.e. totally intractable!) in theory, but often very efficient in practice using the above methods. EUROPA uses an extended version of the basic ideas of a *CSP* called a *Dynamic Constraint Satisfaction Problem* (*DCSP*). A *DCSP* permits addition of new variables and constraints to the problem which is essential as plans evolve with new activities and states and relations between them being created.
- interface to different QP solvers
  - [qpOASES](https://projects.coin-or.org/qpOASES)


Proposed internal/external variable naming update
 - Objective function (F -> J)
 - States (Y -> X)
 - Number of states (ny -> nx)
 - Optimization variables (X -> Z)
 - Number of optimization variables (nx -> nz)
 - Additional linear equality constraints (setup.Y -> setup.H)
 - Additional linear inequality constraints (setup.Z -> setup.G)
 - Parameter matrix in dynamics (setup.G -> ?)
 - Disturbances (setup.d -> setup.v)
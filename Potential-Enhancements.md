

Proposed internal/external variable naming update
 - Objective function (F -> J)
 - States (Y -> X)
 - Number of states (ny -> nx)
 - Optimization variables (X -> Z)
 - Number of optimization variables (nx -> nz)
 - Additional linear equality constraints (setup.Y -> setup.H)
 - Additional linear inequality constraints (setup.Z -> setup.G)
 - Parameter matrix in dynamics (setup.G -> setup.Bp)
 - Disturbances (setup.d -> setup.v); also potential add setup.Bv
 - Symbolic/nonlinear structure (symb -> generic)
 - Symbolic/nonlinear Lagrange term (symb.Ob -> nonlinear.Lagrange or general.Lagrange)
 - Symbolic/nonlinear dynamics (symb.D -> nonlinear.dynamics)
 - Symbolic/nonlinear parameters (symb.paramstr -> ? and symb.param -> ?)
 - Symbolic/nonlinear additional equality constraints (symb.ceq -> nonlinear.h)
 - Symbolic/nonlinear additional inequality constraints (symb.c -> nonlinear.g)
 - Parameter structure (p -> auxdata)


Current changes
 - Symbolic/nonlinear structure (symb -> element)
 - Symbolic/nonlinear dynamics (element.D -> element.dynamics)
 - Symbolic/nonlinear additional equality constraints (element.ceq -> element.h)
 - Symbolic/nonlinear additional inequality constraints (element.cin -> element.g)


Project rename:
 - DTQP-NL to indicate the capability to solve nonlinear dynamic optimization problems
 - Only update project files and not GitHub link?

See commit message for fixes, changes, and new features. Thanks!

Fixes
- Fixed the output of small complex parts in the true solution of the LQRScalar example 
- Fixed a minor bug in DTQP_sensmethods.m

Changes
- Changed the internal data structure to in from p (and p -> in.p). This separates the parameters from the internal DTQP variables
- Changed the required location for t0 and tf to setup.t0 and setup.tf
- Changed where the creation time variables were stored (from opts to in). This ensures that the options structured is consistent between runs
- Changed how some examples save the solution for future reuse (namely in LQRstandard.m, LQRInhomogeneous.m, and BrysonHo109.m). The approach is more manageable using DataHash.m
- Removed (LagrangeInter.m, spyc.m) and added (chebfun.m, legslbdiff.m) to INSTALL_DTQP.m
- Changed the organization/implementation of DTQP_initialize.m
- Changed DTQP_tmatrix.m to more efficiently handle constant matrices
- Changed DTQP_M.m and DTQP_L.m to more efficiently handle sparse matrices along with other performance improvements
- Changed DTQP_solver.m to better handle additional solvers

Features
- Added the option to use two additional solvers/interfaces: cvx and QPoases
- Added DTQP_pts.m which now determines the necessary time mesh, quadrature weights, and differentiation matrix for a selected method. This replaces the previous functions that calculated specific pieces (these functions have been removed). Some of the pieces are now determined using functions in chebfun

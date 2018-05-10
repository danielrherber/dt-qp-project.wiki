See commit message for fixes, changes, and new features. Thanks!

Fixes
- Fixed the output of small complex parts in the true solution of the LQRScalar example 
- Fixed a minor bug in DTQP_sensmethods.m

Changes
- Changed the internal data structure to in from p (and p -> in.p). This separates the parameters from the internal DTQP variables
- Changed the required location for t0 and tf to setup.t0 and setup.tf
- Changed where the creation time variables were stored (from opts to in). This ensures that the options structured is consistent between runs
- Changed how some examples save the solution for future reuse (namely in LQRstandard.m, LQRInhomogeneous.m, and BrysonHo109.m). The approach is more manageable using DataHash.m
- Removed LagrangeInter.m and spyc.m from INSTALL_DTQP.m
- Changed the organization of DTQP_initialize.m

Features
- Added chebfun.m and legslbdiff.m to INSTALL_DTQP.m
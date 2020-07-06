See commit message for fixes, changes, and new features. Thanks!

Fixes
- Fixed a bug in DTQP_scalingLinear.m with incorrect logic for some empty vectors

Changes
- Changed many of the option field names and values. A summary is below:
  - opts.qp -> opts.solver
  - opts.qp.solver -> opts.solver.function 
  - opts.qp.disp -> opts.solver.display
  - opts.qlin -> opts.method
  - opts.qlin.derivativemethod -> opts.method.derivatives
  - opts.qlin.method -> opts.method.form
  - opts.qlin.method = 'ipfmincon' -> opts.method.form = 'nonlinearprogram'
  - opts.qlin.imax -> opts.method.maxiters
  - opts.qlin.improveX0flag -> opts.method.improveguess
  - opts.qp.reorder -> opts.method.reordervariables
  - opts.general.scalerowflag -> opts.method.scalematrixrows

Features
- Added
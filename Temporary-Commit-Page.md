See commit message for fixes, changes, and new features. Thanks!

Fixes
- Fixed 

Changes
- Changed DTQP_path.m to use DTQP_tmultiprod.m instead of DTQP_tmatrix.m

Features
- Added support for initial and final states (see DTQP_IPFMINCON_symb.m and DTQP_IPFMINCON.m; examples in TransferMaxRadius.m, Vanderpol.m, and DTQP_IPFMINCON_symb.m)
- Added nonlin examples Brachistochrone.m, HangGlider.m, and TransferMaxRadius.m 
- Added a completely symbolic formulation for Vanderpol.m
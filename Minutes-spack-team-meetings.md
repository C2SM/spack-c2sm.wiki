# 2021.07.15
- Spack and ICON 
 * only support ICON on tsa with spack, plan is to use it also for daint
 * still hardcoded path in config script 
  solution : remove CSCS_APPS_PATH
- spack PR test
 * currently not working (using cosmo). 
  - Short term, change the plan to provide the full speck (remove the daint plan)
  - Long term : use jenkins file and define work
- online compression for netcdf using zlib. Faster solution use zilb_ng : prepend LD path. Try as link (in cosmo) and run (in zlib_ng) dependency
- Hack module : keep until fix.
- dycore jenkins plan : will be activated

# 2021.07.01
- spack migration to c2sm : all good so far. Documentation updated
- tsa os update : merge PR update when node is going offline , and launch daily spack on tsa at the time the nodes are re-booted
- cosmo serialization : it works, can generate data : need to add slurm argument. Go for it.
- building ICON on tsa with Spack : we can merge
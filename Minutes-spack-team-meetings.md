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

# 2021.04.24
* cray-libsci not compatible with pgi 20.1.1. We create an issue to investigate, we dont know yet where the problem is coming from.
* build dependencies with spack: we take one more week to investigate and decide.
* dom: work in progress. Jonas is working with CSCS to provide help and support for maintaining Dom

# 2021.02.11
* Intro
Spack is package management at APN-C, try to use it for every software with non-system dependencies (eccodes)
We use a central instance - all user source it. 
+ no configuration errors from the user
- if something go wrong in the central instance all user are affected
  Currently issue with spack v0.16
* Contact user in case of issue/re-installation of the shared instance
Currently on the general channel in MeteoSwiss.
Jonas is the contact person.
* How to work/use spack
- try to share packages (do separate version) whenever possible

* COSMO need to find a solution for the release

* Spack admin
- Jonas.
* Testing
Need a better testing strategy
* Regular meeting
by weekly. Try Monday 13:30.
# 2026.12.15
- CSCS-CI => Firecrest: Try to shorten the CI chain
- nightly Santis tests
    - cpu and gpu nightly
    - icon4py on MR when dsyore touched (probably Levante)
    - reference generation visible on MRs
- maintainers of the official ICON spack recipe: Matthieu and Mikael
    - upstreaming community-relevant parts
    - adding build targets:
        - debug: -o0, -mbounds, ...
        - profiling: release + nvtx + ...
        - release: default
- spack in the uenv
    - provide spack from the uenv
    - provide the spack-c2sm recipes
    - no need for cloning sapck-c2sm, nor spack
- MCH building/running with a uenv replicating icon/26.7 on Santis => merged
- refactor build scripts
- EcRad issues
- ICON test coverage

# 2026.11.17
- Adding Santis button back to icon/icon MRs => visible even if not required
    - Ready to be merged, Xavier approved ... but Sergey assigned himself.
    - Final decision to be made at the all hands.
- Our view on the move to icon single repo
    - Make sure we align with NWP communuity view: [existing document](https://gitlab.dkrz.de/icon/icon-nwp/-/work_items/9479), maybe contribute.
    - Ensure that all infrastructural changes are going trought the official procedure => submit a proposal, etc... This ensures all parties are involved from the beginning.
    - Somewhat revert the philosophy => think upfront what should be tested and trigger corresponding optional tests.
       - For both the developpers and gatekeepers
       - Add in the guidelines
       - Document procedure to launch.
       - Enforcing can only happen if the assigned gatekeeper cares about the touched areas.
    - Automatic change of the light color on Mattermost channel reflecting nightly CI status.
    - Suggest to open the weekly gatekeepers meetingto whole community.
    - Keep the procedure for ordering MRs using the Mattermost channel.
    - Take care of the tone of discussion on MM and the MRs.
    - Ensuring gatekeepers from the right community => requires a sync point, either human (weekly meeting with full scope) or technical/automatic.
    - Agree on less status labels.
    - Maybe coexistence of 2 procedures for MRs: label based for NWP, existing one for the rest. => Problematic for the open community.

# 2026.10.20
- rights for Mikael to run nightly CI on icon-nwp master
  Apparently, it's up to an icon-nwp to give Mikael rights to run the nightly CI on a protected branch. Selecting `master` from the web UI is not possible at the moment. Daniel talks to Ralf to know how to do it. Might need the gatekeeper permissions.
- icon-nwp gatekeeper
  concretly starting early next year, still might need permissions now (see above)
- experiments on Levante
    - We need to do make the experiments we want runable on Levante.
    - Daniel has put the testing input data pull already there but Ralf does'nt want to use `make_runscripts` on the CI. Workaround at the moment (if the systematic tests include our experiments) would be to generate the runscript once and hardcode it in the repo.
    - Running it once for getting the test coverage should be fine => Daniel tries to contact Ralf.
- git URL change => spack recipe (Matthieu) + C2SM docs (Matthieu) + CSCS-CI settings (Mikael) + gitlab webhook
- revive discussion on recipe inheritance => refactoring of official recipe
- OSR => trigger tests manually on `master` before. Mikael sends instruction to Xavier to do it.

# 2026.10.01
- new testing procedure for ICON 09/10
    - merges to icon/icon now only require the gitlab tests, so only Levante
    - push for more tests => MCH tests + C2SM.
       - probably after 09/10
    - adapt docuentation on testing ACC changes => launch corresponding tests
    - nightly CI of icon/icon on Santis
       - changes from icon-nwp should propagate with the OSR release
       - bisect if red to identify faulty commit => generate the corresponding script
- UENV for MCH (A100)
    - uenv (equivalent to the one on santis `26.7:v1` without `cdo` and `nccl`) works as expected
- ecrad bug
    - since moving from arrays to pointers, failures on multinode configs for Clarissa and Chritian Z.
    - As Christoph M. if he worked on it already.
- follow-up again icon4py merge => nightly icon4py test done (when the permission is given to Mikael)
- follow-up CSCS-CI on Balfrin + icontest user
    - pending
    - CSCS-CI now supposed to run on Linard
    - service account => handover from Will to Mikael done. CSCS-CI runs on Santis with service account.
    - icontest user => still needed for MCH. Xavier can connect as icontest ATM
- ICON gatekeeper at C2SM??
    - first at least join the MM gatekeepers channel
    - name for tomorrow!

# 2026.08.18
- icon4py merge follow-up
    - nightly CI for `+icon4py`
        - Notification in case of failure? (contact Andreas Fink)
    - ICON Gatekeeper from C2SM? => discuss internally
    - ETH relevant cases
- uenv for Balfrin
    - Use this santis recipe as basis: https://github.com/C2SM/software-stack-recipes/tree/icon/26.7_v1/recipes/icon/26.7/gh200
    - Xavier makes the offificial request to CSCS
- release and patch tagging convention for spack-c2sm => use with current nvhpc issue on Balfrin
    - PR from Daniel with updated convention / workflow
- CSCS-CI on blafrin
    - Sparsely running but mostly hanging.
    - Need to make sure the support is more responsive when we move ICON CI from buildbot to CSCS-CI (add to MCH contract?)

# 2026.07.15
- sapck-c2sm `v1.1.1.0` released
- `icon:26.7:v1` deployed
- MCH can start with spack-c2sm and uenv above for gh200
    - CSCS deploys for MCH on a100
- [build & squash workflow](https://github.com/C2SM/squash-icon) advertised, will be used for coupled cases.
- ensure MPI version is the same for icon4py and icon
    - [ ] check actual requirement
    - [ ] check what actually happens at build time
- Non validating variables
    - plot the cpu AND gpu spreads
    - Probtest with ["representative" member selection](https://github.com/C2SM/Tasks-Support/issues/182)
    - "fix" by applying a factor to ill-behaved variables?
- Tests on Balfrin and Santis red after the merge of `master` into `add_icon4py`
    - regenerate references/tolerances
- current `create_target_header` issue in `add_icon4py`
    - overalapping case patterns
    - currently being refactored
- `mkexp` vs `make_runscripts` => unify?
    - define strategy => need deeper look at mkexp + strategy of others
    - potentially subsequent hackathon
- "Technical debt" for [CI](https://github.com/C2SM/Tasks-Support/issues/199) and [spack+uenv](https://github.com/C2SM/Tasks-Support/issues/200)

# 2026.06.16
- Validation of ICON with new uenv
   - Probtest not validating with new env, likely due to RBF
   - Tested with +33h simulation : looks ok
   - testing with pre-computed RBF coefficient, Dylan, Philipp (Stark) and Christoph can help there
   - CPU-GPU validation is still pending, 3 already validated and one failling, to be further checked
- MCH uenv upgrade
   - Xavier will open a ticket to get same uenv + eccodes and cosmo-definition
   - need to change eccode build with jasper
- New building procedure for build ICON
  - how to integrate icon4py
  - currently not possible to concretize everything together: we take icon4py out and build separately using uv/pip
    - first build icon4py
    - relocate
    - build icon with spack
    - everything is then in the squashfs image
  - build from devshm
- ICON4py and EXCLAIM merge CI
  - trying to get the above working in the CI
  - it is blocking the merge
- Surprise OS upgrade tomorrow
  - CSCS and EXCLAIM did not communicated with C2SM on time
  - Currently this may or may not work
- Planning Linard A100 and GH200 testing
  1. Testing current operational software stack (v8+ICON) on Linard with A100
  2. Testing new uenv with ICON on A100
  3. Testing new uenv with ICON on GH200 on Linard / who to validate against CPU  ? on grace or x86
- Kenda and C2SM and Santis
  - MCH will probably make a proposal to run Kenda (Data assimilation) on Santis
  - might also be used by groups at ETH, there might be more synergies in the future
- Extract nvhpc version from test: maybe we just add it in the documentation
- Will there me some training on building uenv : Mathier will talk with Ben.

# 2026.05.18
- Upgrading software stack and spack for ICON at MCH
  - new software stack of ICON in June based on spack 1.x
  - use a uenv for ICON only
  - deploy in operation in fall at MCH
  - C2SM has something, all latest except eccodes. Hdf5 has an issue. C2SM (Mikael) is doing further test and will contact Xavier once completed.
  - to use icon uenv MCH should change to CSCS CI
- Receipe for ICON with DSL
  - there is now a requirement.txt in icon4py, we need to adapt to use this also when building with spack.
- CI for EXCLAIM and ICON
  - regular test, without gt4py, are working
  - tests with gt4py are failing currently¨
  - Xavier should ask CSCS how to organize new service accoutns for CI , one per project or one for all
  


# 2026.04.15
- Upgrade spack 1.0 c2sm and uenv at MCH
  - plan to upgrade software stack + spack 1.0 and use dedicated uenv for ICON (GH200 capable)
  - timeline summer 2026
- Upgrade spack 1.0 c2sm and uenv at C2SM
  - plan to upgrade software stack - update to all to latest version
  - need to check which cuda version can be used, seems cuda 12.8.0 is ok
  - nvhpc 26.1
  - cray-mpich ?
  - timeline Mai 2026
  - C2SM will provide a road map of the different step for the upgrade
  - Open question if MCH wants an icon version in the uenv
- spack c2sm ci
   - PR using firecrest, decision : we will go for CSCS CI. Already working for Santis, we can reuse for balfrin. 
   - it is currently failing on Santis because of os upgrade. icontools test is failing. 
   - We should update which version of icon is build
- ICON CI & EXCLAIM merge
  - test are not working for now
  - need
  - CI should still work with Fortran + OpenACC code
  - 3 cases are still failing
  - strategy: compilte without GT4py and test Fortran+OpenACC
- Jenkins will be updated
- Santis vs Balfrin is only 1.1x, seems to be horizontal advection and com. this would be something to loog at.

# 2026.02.23
- Spack 1.1.1
* hackathon took place in February, good progress not everything ready
* we have some CI pipeline, including github actions + nightly test at CSCS. In adition we can test a given package with trigger phrase in PR
* we removed all package we were not aware off : contact maintainer of removed package - Daniel MeteoSwiss, Mathieu contact the others
* how to rolle out / merge / timeline : 
        * merge of the PR in spack-c2sm : once exclaim is ready
        * on Balfrin : we create a new v8 using spack v1.0 - mid April
        * on Santis  : do no release to user for now, waiting for new software stack
- CSCS CI 
* we should have it on Balfrin, start testing with ML forecast Varda
* plan would be to replace BB with CSCS CI
- ICON EXCLAIM merge
* Plan is to have it complete by end of March
- need to adapt the CI
- start with keeping without gt4py for the MR  +  optional gt4py
- and a nightly build with gt4py

# 2026.01.28
- Spack 1.1.1 : planning a hackathon on the 4.1.26 : 
  * update and make spack-c2sm ligher weight
  * try to move as much as possible to upstream spack
  * we take advantage of the fact that spack was split between the spack software and the reciepe. It is now easier to upstream, need to provide a maintainer and test.
  * make the new spack-c2sm use the new spack
  * upgrade all remaining packages
  * split test of building (for merging), and actual test at CSCS (only nightly) for CI
  * we still need spack-c2sm for private repo and specific option, but we should make it as small as possible
- Upstreaming cosmo eccodes definition package to spack : warning there is a new name (now reflecting the name of the repo)
- spack for ICON-EXCLAIM and merging back : we will recommend to the other partner to also use spack
- ICON-EXCLAIM repo will be gone once merged back in icon-nwp, Q2 2026
- Container on Alps: it is not possible to run a container on Balfrin and Santis.
   * Xavier will ask CSCS what are the plans for Balfrin / Alps
   * Probably need different solutions until October
- We would like to use a container for Probtest also on Balfrin for LETKF, Daniel is working on it. For ICON we wait until we can use same container engine on Santis and Balfrin.
- ICON Exclaim training : 3h training from EXCLAIM dev to the C2SM core team. C2SM is suppose to support key configurations running with the EXCLAIM code, starting in March 2026.
- ICON open dev: Annika will likely go. Xavier will be looking from MeteoSwiss side if someone is going.


# 2025.12.17
- Is performance comparison Säntis - Balfrin still needed : yes, at least one comparison to see if there are potential low hanging fruit
- Build times on Säntis & Balfrin
  - Compile on compute nodes on /dev/shm on Balfrin : 
  - Where do the differences between Balfrin & Säntis come from  : we don't know
  - Add `+pgi-inlib` and `+cuda-graph` to spack.yaml for Säntis? : need to be tested - at least nightly.
    - could be added in a "production" configuration/builder

- Balfrin on C2SM User Landing Page : yes, Daniel will migrate the build instruction and put a link in the MCH internal
- Quick update on GPU to GPU communication issue: 3 test with g2g, without and with another option (thp_never) : still unclear if only in the coupled setup
    - maybe trying with low timing granularity because there might be an effect from acc wait
    - G2G seems to be slower on Santis
    - maybe could be a mapping problem ?
- Spack C2SM versioning: 
   * there is a naming convention: SPACK_VERSION.SPACK_C2SM
   * all admin can create a release / tag
   * tag should be coordinated on the slack channel
   * @Mikael will review permissions
   
- Plan from spack 1.0 migration:
  * Make a migration hackathon
  * need to define order of what need to be updated first, e.g. uenv vs spack
  * maybe review testing
  * Daniel and Matthieu make a plan and set a date for Hackathon, we should ask Ben



# 2025.10.20
- Migrated BB from balfrin to balfrinew
- Spack v1.0: no update
- Speed up build job in CI
  - Save spack.lock
  - Clone and build on /dev/shm
- Find space to discuss changes in infrastructure of ICON beforehand

# 2025.09.22
- Spack
   - Update to spack v1: start in November
- testing-input-data
   - renew token and see what happens

# 2025.08.22
- Spack
   - Discuss: Compiling without emvorado uses eccodes%gcc instead of eccodes%nvhpc, which leads to weird "libgomp: TODO" error.  
   - [ ] nvhpc will be added to the spec at least for santis, possibly also for balfrin 
     
   - `+comin` on CPU : there was an issue which was resolved in recent spack version. The fix was incorporated in our current spack version. On GPU there was no issue.
- spack v1.0
   - `v1.0.1` is [out](https://github.com/spack/spack/releases) => plan for bumping spack-c2sm and uenvs.
   - Matthieu will ask Ben about the timeline on having spack v1 with uenv which is a pre-requist.
- CI
   - mpi & nproma test fail on CPU, nproma test fails on GPU for mch_opr_r19b07_* cases (and others) on Balfrin & Säntis
      - Currently it validates in the sense of tolerances, this is enough in principle as bit identity is not guaranteed.
      - We could add a decomposition test with MPI using same tolerance on GPU or add a documentation for this.
   - Two-moment test cases on Säntis
      - test are not passing on Säntis, it needs some workaroud which them make it slower on Balfrin -> not a solution
      - a better solution would be to change the types in the microphysics : this seems to solve the problem, Axel would be ok with this, there is MR
   - Compile time
      - compiling on devshem helps a bit but not very significant
      - CI takes ca 35 min, this is ok for now
      - put it on hold for now
      - possibly add an option for compiling on devshem
   - New CI at DKRZ / MPI-M and testing procedure
      - it does not affect us directly
      - we could help DKRZ to add some of the NWP physics test on levante,
- Documentation ICON
   - Add list of test cases per builder
   - Add description how to add test case


# 2025.06.20
- ci
   - Test cases on Säntis
   - Matthieu checks mch_opr_r04b07_sstice_inst
   - Check with Christian about nesting
   - change of eccodes version will break CI on Säntis -> new uenv necessary
- BuildBot
   - Put necessary data on GitLFS for levante tests
   - Test MRs on levante and have nightly builds on Balfrin and Säntis once testing is in place
- Spack 1.0
   - Plan to migrate before the end of the year
- Default compiling options on Säntis
   - add `nvmalloc` in link flags. Investigate `pgi-inlib` (slower build but brings performance. Dmitry says ECRAD 2x) but do not use it without testing.
   - ask Spack to build without dependencies


# 2025.05.19
- spack : 
   - currently no development
   - who has the lead on C2SM side
   - plan update to spack 1.0 or later possibly for october 2025, upgrade nvhpc on balfrin and santis
   - seems no change needed because of exclaim : need to be coordinated with EXCLAIM and C2SM
- uenv
   - new image for santis: uenv image pull build::icon/25.2:v3
   - this need to be tested for icon-exclaim (only) on balfrin : build::icon/25.2:1773507487
   - this will then be availabe as uenv image pull build::icon/25.2:v3
   - convention same uenv name means all the library versions are the same
   - need to define the deployement
   - may consider forcing spack icon build to build no dependencies
- ci
   - icon-ci on Santis is working, but there are some issues  : does not work when restarting single jobs. Only some users can do it, but it get also automatically triggered in some cases - probably work with a full re-run 
   - [x] @annika : test if full restart work
   - need to figure out why we need one commit when restarting the CSCS CI
   - [x] @annika : check with Andreas if this can be tested
   - eccodes-definintion not set correctly: setting files
- icon-doc
   - remember to add new documentation : https://docs.icon-model.org/
- compilation time on Alps / capstor focus on CI : @daniel will create a C2SM tasks
- next meeting

# 2025.04.07
- change meeting to devops+spack where to write minutes and tasks : C2SM will find a place
- who should attend : C2SM core team
- spack status : release planning, any news issue
   - MeteoSwiss currently using v0.22.2.1 in master and C2SM v0.22.2.2 (in icon.git)
- uenv : s
     - stays with 22 as long as it fine - C2SM need 0.22.3 because module were not working
     - repo is now split, so we can now build the pipeline - now we have a C2SM repo, currently only Matthieu and maybe Xavier can trigger the pipeline - need to discuss with Ben. This allows to build and deploy in the build registry. We could have identical uenv for Balfrin and Santis.
- spack v1.0 : this will be coming in June 2025 
- ICON spack : Sergey will make a new version with the next ICON OSR : he will ping us for review
- ICON doc: add testing info in the general doc : https://docs.icon-model.org/
- compilation time on Alps / capstor : this is an issue - proposition from CSCS to build on dev/shm, would need to re-deploy exe for test
- [ ] @xavier: create a C2SM task  
- CSCS-CI for ICON - status and news : currently deactivated, probably can be reactivated
- On Santis all MPI and nproma test are failing : this will need some investigation
- C2SM: seems with the new version of the cray-mpich async IO with 2 sided communication is broken
- spack exclaim : currently no spack package for EXCLAIM - this will need further discussion at some point
- check spack issues

next meeting 19.05.2025 - 11:30-12:30

# 2024.12.12
* spack v0.22 and mch-environment/v8
  - dev branch is green
  - Xavier will find out if the fix/jenkins branch of uenv will be merged. Ben knows.
* Future meetings will be organized by Daniel
  - and will also be about DevOps

# 2024.11.26
* v7
  - Will be discussed by MCH
* uenv with spack v0.22
* Dominic's wrap up
* @Xavier ask CSCS how to deploy a uenv on Balfrin, especially the one also used on Tödi.

# 2024.11.12
* uenv with spack v0.22
* icon package
* know-how transfer from Dominic
* Open issues

# 2024.10.29
* Only Dominic showed up.

# 2024.10.15
* uenv with spack v0.22 on Balfrin
  - OpenBLAS fails to build
  - CrayMpich fails to build 

# 2024.10.01
* Demo https://github.com/C2SM/spack-c2sm/pull/1003
* Icon package in spack
  - It was introduced in spack v0.22
  - Matthieu provides a uenv with spack v0.22 on Balfrin (in the week of the 14th Oct.)
  - Dominic will do the initial adaption so we can make plans, based on it.
  - Tentative week to update, early Nov.
* Spack on Alps

# 2024.09.03
* Icon Variants
  - We hold them until the Flag injection thing is solved.
* Flag injection
  - Doesn't work always.
  - Matthieu and Dominic will look into it.

# 2024.08.06
* Strategy of spack-c2sm for the remainder of the year
  - Drop old machines + remove the upstream things used for Daint
  - Simplify sysconfigs to achieve a machine independent config
  - Upgrade to spack v0.22
  - Make use of Sergey's package description of ICON
  - Add Santis to CI
  - Simplify CI

# 2024.07.23
* Discontinue support of Tsa, Daint, Dom in main.
  - MCH thinks Tsa is no longer used. But we wait for the thumbs up.
  - Jonas will think about how to test COSMO, infero, int2lm and oasis.
* Flaky test
  - They are slowing CI down.
* Jenkins triggers
  - Reevaluate once Daint is powered off.
  - MCH's reasoning why to do it: https://meteoswiss.atlassian.net/wiki/spaces/APN/pages/235736706/Deprecation+of+GitHub+keywords+triggers+for+Jenkins+plans
* Future mch-environment/v7 on Balfrin
  - Currently we think the problem is in eccodes.

# 2024.07.08
* Icon Alps building
  - hdf5%gcc caused an issue with emvorado and rttov (because there's a fortran interface)
  - openblas with gcc doesn't match the references, which it wont anyway.
* Icon Balfrin building
  - mch-environment/v7 with spack v0.21 has a hdf5 problem.
* Uenv CI
  - Tests work

# 2024.06.25
* py-tabulate
  - The package was extended with v0.8.10, but that extension was never upstreamed. Dominic took care of it: [/scratch/mch/jenkins/workspace/stackyspack_PR-4](https://github.com/spack/spack/pull/44604/files). Please always upstream to help reduce the long term maintenance cost of spack-c2sm.

# 2024.06.11
* mch-environment/v6 update
  - Waiting on CSCS
  - Matthieu will reach out to Ben
* uenvs in CI
  - We need Balfrin's uenv in the uenv registry
* StackySpack
  - This is Dominic's experiment to strip away as much complexity as possible with loosing as little functionality as possible.
* Spack on Euler
  - Euler will come with software installed by spack
  - There's no nice curated compilers.yaml etc.

# 2024.05.28
* mch-environment/v6 update
  - Waiting on CSCS
* Alps infrastructure
  - Replaced python's unittest with pytest
  - Tests can be called for different uenvs
  - A version of icon was compiled on Säntis
* Icon and Spack version
  - Icon contains a lot of spack-c2sm versions. We only need the versions in the spack_tag, everything else can be removed.

# 2024.05.14
* Finally upgrade spack to v0.21.1!
  - There's a problem with MPI and HD5 in mch-environment/v6. Dominic will look into it.
  - We decided to merge dev_v0.21.1 even though the blas/lapack problem on Daint remains.
* pytest fixtures
  - We agreed that the proposed solution shall be implemented.

# 2024.04.30
* spack v0.21.1
  - Icon4py gt4py is fixed.
  - icon exclaim still has a problem with lapack + blas on Daint
* machine locking
  - we'll try without locking spack-c2sm and fall back to locking if required.
  - The uenvs group libraries together. Thus deprecation of old versions can happen bunch by bunch, rather than lib by lib. That scales well.


# 2024.04.16
* spack v0.21.1
  - Gt4Py issues. Bumping up the typing extension versions doesn't help. The package concretizes to 2 versions of pip.
  - Using externally installed packages might give more insight where the problem is coming form.
  - We need a team of experts, spack, icon-dsl, gt4py to tackle to issues together.
* Open issues

# 2024.04.02
* spack v0.21.1
  - There are still red tests.
  - We can drop support of Daint, for the failing Icon tests.
  - Issue has been raised Feb 14th: https://github.com/C2SM/spack-c2sm/issues/911 . Icon Exclaim with Gt4py doesn't build.
  - Xavier will forward the issue to the Exclaim board.
* Icon build system
  - We don't have any intel.
* Open issues


# 2024.03.19
* spack v0.21.1
  - There are still red tests. We're in no hurry, so we wait for Jonas.
* Icon package with Sergey
  - John Biscomb is trying to use CMake to build ICON, thus it's not the right time to create a spack package.
  - Dominic is not going to proceed on the Icon package for spack, for now.
* Stackinator
  - C2SM will use the Stackinator to create user environments.
  - There will be project based software stacks.
  - MCH encountered a problem with the mounted squashfs in scripts that call other scripts and some of them are auto-generated. Some nested environments didn't see the squashfs. We think there is a way to make it work, we just decided it's too much work for us, since we mount uenvs permanently.


# 2024.03.05
* spack update is blocked by some gt4py dependencies. There's is a plan to go forward. This will be the last version supported for Daint.

# 2024.02.20
* replace blas/lapack on Daint
  - numpy conflicts with nvhpc's built-in blas/lapack
  - How do we progress?
    It's maintaining two versions of spack vs. updating spack on Daint and solving the blas/lapack problem.
    Abishek will bring this to the EXCLAIM team.
* upgrade to spack 0.21.1
  - Daint runs but Tsa and Balfrin pose a problem. Dominic will look into it.
* spack-c2sm with a squashfs
  - reusing the installed libs failed at first for Matthieu.

# 2024.02.06
* Fork is superseded by upgrade to spack v0.21.1. We expect this to be merged before MCH goes into production.
* Dominic will invite Matthieu to the spack-c2sm meeting.

# 2024.01.23
* Introduce Sergey's package of Icontools
  - Current package not working with MPI (EXCLAIM might need it)
  - Licence not clarified with Sergey
  - Xavier organises meeting with Sergey about ICON spack packages
* Work on Spack to be ready for Alps
  - Automatic detection of upstream instances
  - Dominic knows more about this workflow, scripts are part of spack-c2sm
  - May be difficult with BuildBot
* Sam and Abishek work on Pre-Alps
  - Plan is to use spack-c2sm eventually
* Fork of Dominic
  - Better use fork at C2SM, ask Dominic
  - Jonas makes fork into C2SM


# 2024.01.09
Happy New Year
* `--enable-loop-exchange` and `-disable-loop-exchange` both set for GPU-build of ICON
    * Issue is open: https://github.com/C2SM/spack-c2sm/issues/897
    * Extend Icon package to support DSL's fused options. -> next DSL planning
    * Extend Icon package to support DSL's serialized option. -> next DSL planning
* dev-build
    * dev_path problem with Jenkin's "@" in the file path is fixed, by reconfiguring Jenkins.
    * flexpart and fdb use dev-build
* Icon has "extra-config-args" now
    * This can be used as `extra-config-args=--disable-something`
    * This can be MISused as `extra-config-args=--enable-fused`
* Separate machine config from spack-c2sm
    * John will give input

# 2023.12.12
* With spack v0.20 apparently `spack dev-build <package> @<my_string>` doesn't work any more and no longer shows up in their Developer Workflows Tutorial. But if the version specifier matches a known version, spack will use the local repository and treat it as if it was the specified version.
    * The tutorial shifted from dev-build (back in 2019)
https://spack-tutorial.readthedocs.io/en/lanl19/tutorial_developer_workflows.html
to using spack environments (latest tutorial)
https://spack-tutorial.readthedocs.io/en/latest/tutorial_developer_workflows.html
  * Problem if dev_path=workspace/my_plan@2/, Jonas open a ticket at CSCS to fix Jenkins
* How to have more flexibility with the ICON package
   - spack provides "fflags" "cflags" and "cppflags", can be defined in `spack.yaml`
   - make variant to pass configure-options, Jonas opens issue about that
* ICON package: Different set of debugging flags
 - Open an issue to keep for early next year, Jonas opens issue
* CMake build option for icon4py stencils in icon-exclaim, Jonas checks how fortran-support implements this
* Status of discussion regarding spack refactoring, will be discussed on Wednesday

# 2023.11.28
* ICON package
    * Sergey has been informed in greater detail. We're going to meet with him.
* Package maintainers
    * Dominic will create an issues, so we can tackle the problem async.
* Testing of package's branches
    * Assigned!
* Daint's upstream
    * Abishek is working on populating the upstream more.
* New gt4py version is causing issues
    * Abishek is having some issues with a PR.
* Balfrin upgrade
    * We'll keep you updated about the upgrade in Slack.

# 2023.11.14
* Testing of branches in spack-c2sm
    * Jonas creates a tag for icon-c2sm and updates the tests.
    * Dominic identifies all packages that have tests based on branches, contacts the owners.
    * Beginning of December we will remove tests of branches if they fail.
    * ICON-C will pick up the task to extend the BB scripts such that they can be launched by BB, users, spack.
* Balfrin upgrade
    * 22.Nov an update is scheduled for Balfrin

# 2023.10.17
* Dominic adds concertizer reuse=True in sysconfigs.
* Vial has PR and worked pretty smoothly.

# 2023.10.03
* icon4py
    * New dependencies were added, some of them are now optional, but this hasn't made it to spack-c2sm yet.
    * There's a problem with maybe nested venvs, surely with "contaminated" PYTHONPATH. Resetting PYTHONPATH is a solution, https://github.com/C2SM/spack-c2sm/compare/main...nested_venv might be an other one.
    * Daint's upstream is less populated than before, thus the builds of the CI of icon4py, icon-dsl, gt4py take longer.
* ICON in spack
    * Sergey hesitated to collaborate, thus Dominic closed the PR https://github.com/spack/spack/pull/40043

# 2023.09.19
* LD_LIBRARY_PATH in spack v0.20
    * we need to test it to see if it affects anything
* spack-c2sm testing
    * ICON22 will look into using C2SM's testing script in icon-nwp
* spack for COSMO
    * Ulrich Schättler is considering using spack to fetch dependencies of ICON.
    * Dominic is trying to put Sergey's ICON package and deps into spack/spack.

# 2023.09.05
* Michael's problem with flexpart-cosmo
    * dev-build works, but install doesn't
* Tsa v0.20.1
    * no timeline yet
* MCH is experimenting with a binary cache
    * MCH will let the other spack dev's know about the ongoing work.
* ICON-DSL PRs coming in and new packages

# 2023.08.22
* fix needed for fc-group variant for v0.20.1
    * needed some adjusting, since ";" is not allowed in a spec in v0.20.1
    * We need to take a decision if v0.20.1 should run on Tsa.
* Alps, Spack and EXCLAIM
    * Preliminary access is given to a Alps vCluster (H100 ?) to EXCLAIM
    * Coordination with a bigger audience of EXCLAIM need to happen
* PyBind issue
    * Enrique is back as of today and will look into it.
* Icon-DSL dependencies on Balfrin
    * MCH will discuss internally if EXCLAIM should directly ask for upstream change requests.
* Spack long path issue
    * Paths can't be longer than 127 characters.
    * On BuildBot the cache-folder is moved to the same level as spack-c2sm.

# 2023.08.8
* srun related arguments in cosmo-dycore
    * The quoted variants don't work in spack v0.20
    * We move the machine specific slurm instructions to the cosmo repository
* py-pybind11 version lock
    * gt4py uses the system python instead of the one provided by spack
* isolate CI runs with `export SPACK_DISABLE_LOCAL_CONFIG=true` and `export SPACK_USER_CACHE_PATH="$parent_dir"/user-cache`
    * We could put this into spack-c2sm/setup-env.sh
* clean up after spack update
    * Dominic will look into this once Balfrin is back
    * We need documentation what to delete if variants are changed in the spack env and if the icon configure is edited

# 2023.07.25
* spack clean up daint : Xavier will send a mail Friday , removal 16.08.2023 - contact support@c2sm.ethz.ch
* spack icon testing: cannot see the log file. Should have the log in case of failure.
    * currently issue with Jenkins cloning dkrz repo
    * possibly review the list of test
    * check if srun works for compiling on Balfrin
* In packages one should use the variant not using the spec
* Review the icon package : after october 2 in view for Alps
* spack env activate side effect: inform user for the time being, discuss with CSCS. take further action later.


# 2023.07.11
* Sam Kellerhals is back. Dominic sends new doodle.
* End support for spack-c2sm v0.17.0.1
  * Deletion of upstream on Daint is okay
* End support for spack-c2sm v0.18.0.0 - v0.18.1.3
  * Deletion of upstream on Daint is okay
* Upstream with DSL deps on Balfrin
  * Jonas sends list of dependencies.
  * Dominic creates design document at MCH.
* Icon package

# 2023.06.27
* Sam Kellerhals will be back on July 10th. So the new meeting slot has to wait.

# 2023.05.30
* "Makes icon a CudaPackage" PR
```
# sysconfigs/<machine>/packages.yaml

packages:
  all:
    variants: cuda_arch=80
```

```
# spack.yaml
spack:
  specs:
  - icon @develop %nvhpc gpu=80
```
https://github.com/C2SM/spack-c2sm/blob/main/test/system_test.py#L254-L267:
```
    def test_install_c2sm_test_cpu_gcc(self):
        spack_env_dev_install_and_test(
            'config/cscs/spack/v0.18.1.1/daint_cpu_gcc', 'icon-2.6.6')
```
uses the old API. How do we proceed?
Solution: Create a tag icon-2.6.6.1


# 2023.05.16
* Dominic creates doodle for other time slot of spack meeting
* upstream PR
* https://github.com/C2SM/spack-c2sm/issues/738

# 2023.05.02
* Rttov in upstream on Daint
* Discuss BB implementation (after discussion with Ralf from DKRZ)
* Upstream strategy on Daint/Balfrin
* Tests of Python packages don't find key-modules shipped with spack for dev-build
  - https://github.com/C2SM/spack-c2sm/issues/721
  - As Jenkins-user only!
* cuda-gcc variant in ICON
  - unused and untested
  - a lot of code in `package.py` of ICON
  - Remove? Yes!

# 2023.04.04
* Balfrin update
  - There was a caching problem on BuildBot on Balfrin. It was due to the old version of spack-c2sm in use. Newer version solve this. Moving forward with icon will solve the problem eventually.
  - Dominic will ask CSCS to provide OpenBLAS in the upstream.
* Compilation on Daint
  - Should we provide a non-spack compilation for ICON?
  - MCH and C2SM are not interested to support one. Will and Sergey are though.
* Exclaim
  - latest icon4py and gt4py are building
  - some design around variants are going on
  - Abishek will organize a meeting to review the design of the build system

# 2023.03.21
* dace fix
  - The icon package needs a variant for it #697
* dace plus serialbox fix
  - Creates a decoding error.
* Find a solution to do something like this: `spack install icon fcgroup='(DACE,externals/dace_icon,-O1),(JSBACH,externals/jsbach_icon,-O0)'`
# 2023.02.21
* Publish spack-c2sm v0.18.1.1 today?
  - Dominic will create v0.18.1.0 on dev_v0.18.1
  - We merge everything into main and create v0.18.1.1
  - Dominic organizes a dedicated clean-up day in the week of the 6th March
* test_cosmo.py for c2sm-features like version broken -> removed and fix in later release
* ICON DSL
  - Jonas is visiting Exclaim tomorrow, and they start working on ICON DSL
  - gt4py has a tag
# 2023.02.7
* Icon on Balfrin
  - Dominic will create a PR for that test
* [ICON-PR](https://github.com/C2SM/spack-c2sm/pull/595)
  - We still need to handle cosmo-eccodes-definitions
* A stable branch of spack-c2sm for buildbot should work
* Timeline for v0.18.1.1
  - Daint upgrade was postponed ~end of February
  - Make decisions on Thursday 16.Feb 14:00-15:00
  - Upstream for Daint is ready to be tested. MCH decided to not have an upstream on Tsa.
* Features for v0.18.1.2
  - ICON as a CudaPackage
* Docs
  - There are now preview actions that preview the docs and post it to every PR commit.
  - Jonas startet overhauling the docs for v0.18.1.1
* icon4py and gt4py versions
  - A first tag maybe after the functional merge


# 2023.01.24
* Spack v 0.18.1 unable to run ICON with Serialbox [Ticket at CSCS pending](https://jira.cscs.ch/plugins/servlet/desk/portal/1/SD-57419), possible discussion points below:
  - Stick to v0.17.1 on Daint
  - Get rid of Serialbox on Daint
  - Only support v0.17.1 for GPU-devs, users use v0.18.1
  - Introduce v0.18.1 on Alps not on Daint
  - Transfer to pure Spack package to avoid divergence between EXCLAIM and MCH/C2SM
  - problem solved, Serialbox needs to be linked statically!
* Spack locking problem
  - A deadlock when two processes try to upgrade a lock from read to write
  - A conceptual bug when a process tries to "upgrade" a "non-lock" to a write-lock
* Upstreams
  - Tsa: Claw fails because Ant fails: Unable to find a javac compiler; com.sun.tools.javac.Main is not on the classpath. Perhaps JAVA_HOME does not point to the JDK. It is currently set to "/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.302.b08-0.el7_9.x86_64/jre"
  - Daint: Claw fails because Ant fails because OpenJDK fails: Permission denied: '/project/g110/spack/upstream/daint_v1/openjdk/11.0.15_10/gcc/vva3wvrqfcoaktjumjsyi3kd75hep6vr/legal/jdk.localedata/thaidict.md'
* Test overview v0.18.1 https://github.com/C2SM/spack-c2sm/issues/624
  - Decisions are added in issue
# 2023.01.10
* Daint upgrade
  - Go-No-Go Meeting 17.Jan
  - Upgrade 17.Feb
  - Icon and Cosmo seem to work. Not validating but running.
* Status of spack-c2sm v0.18.1
  - Sam and Abishek will ask for Versions in Py4Icon and Gt4Py
* problems with mo_util_texthash.f90 with Serialbox and nvidia for Sergey's package of icon
  - not with the old package of icon
  - Jonas will ask for help. Maybe Sergey, Xavier or Pirmin can help.
* Docs (MD or io-page)
  - Michael takes a look of how to make io pages work for multiple versions and maybe with a preview function of the rendering
* Agree on upstream content for Tsa and Daint
  - We start an experiment in a new branch
  - Dominic installs an upstream for Tsa and Daint on project/g110 with a Jenkins plan and pings Michael
  - Michael makes use of the upstream and tests it

# 2022.12.20

* Piz Daint upgrade 15.2.22
  - Upgrade to nvhpc 22.3
  - We're looking for help from the Exclaim devs
* srun testing
  - also for dev_v0.18.1 now
* Next meeting
  - Xavier deletes the invite. Dominic sends out new ones.
* gt4py and icon4py as Spack packages
* Update from v0.18.1
   - cosmo,cosmo-dycore and int2lm run on Daint
   - icon runs on GPU as well
* Upstream instances, release management v0.18.1
   - Dominic presented an idea of versioned, immutable upstreams.
* Sergey's icon package was adopted to work on daint.
   - Current plan to introduce it after Piz Daint's update 15.2.22
* Icon-Exclaim works now with dev-build, spack environments and buildbot.

# 2022.11.29
Participants: Xavier, Jonas, Michael, Abishek, Dominic

* Linking error on Piz Daint with nvhpc
  - There's a problem with nvhpc that Theo and Harmen couldn't solve. There's a workaround right now. We still seek for a better solution.
* Coordinate future of COSMO install commands
  - Jonas suggests to keep `installcosmo` and `devbuildcosmo`. We agree.
  - C2SM will take care of COSMO on Daint, MCH on Tsa.
* `cosmo ~eccodes` doesn't work anymore. Cosmo [`depends_on('cosmo-grib-api-definitions', when='~eccodes')`](https://github.com/C2SM/spack-c2sm/blob/master/packages/cosmo/package.py#L56), which uses [github.com/elsagermann/libgrib-api-cosmo-resources](https://github.com/C2SM/spack-c2sm/blob/master/packages/cosmo-grib-api-definitions/package.py#L33), which doesn't exist anymore. What do we do?
  - Remove grib from cosmo and fix +eccodes, and remove cosmo-grib-api-definitions?
  - It's in [https://github.com/C2SM-RCM/libgrib-api-cosmo-resources](https://github.com/C2SM-RCM/libgrib-api-cosmo-resources). Dominic creates an issue to clean it up with Xavier
* icon4py
   - missing setup.py, pyproject.toml etc.
   - It's set up as namespace packages, thus setup.py in each folder. This gives you the option to not install them all, but choose.
   - Samuel and Jonas will have a look at it, maybe Enrique or Hannes as well.
* blas/lapack libs for ICON package of Sergey
   - When building blas/lapack the tolerance tests fail.
   - We need to discuss this with the experts (Annika).
* Dominic invites Abishek and Samuel to MeteoSwiss Slack.

# 2022.11.15
Participants: Carlos, Michael, Dominic
* Exclaim
  * Abishek will join the spack team next meeting.
  * Will tries to merge Sergey's package of ICON. We directed him to dev_v0.18.1
* Cosmo with spack env
  * There's progress and it looks promising so far.
  * In the end one env for CPU and GPU should be enough and it should go into the package's repo.
* dev_0.18.1
  * We need to work out an upstream model for Piz Daint, only accessible for BuildBot.
  * ~Dusk and dawn can be removed~ (edit: This was based on a wrong assumption)
  * omni-xmod-pool, omnicompiler and xcodeml-tools need to be discussed with Xavier

# 2022.10.18
Participants: Jonas, Michael, Dominic, Xavier
* Upcoming Daint upgrade
  * We don't expect an upgrade, but in any case we would be ready. Communication from CSCS is on short notice and conflicting.
* nvhpc fix
  * A Macro is missing. A Module from CSCS fixes it.
* PR feedback
  * PR is open. Dominic will review.
* spack v0.18.1
  * 1.Nov 13:30-14:30 introduction of new work flow. pros and cons. Future work. Outlook and possibilities.
* Jenkins files
  * All Jenkins plans should have an owner. Xavier and Jonas will inform Users about it.
  * From Nov 18 we will start to delete Plans without owners.

# 2022.10.4
Participants: Carlos, Xavier, Jonas, Dominic
* Coordinate upcoming Daint upgrade
  * 19.Oct
  * Dom is ready now
  * Cosmo, Int2lm, Icontools works fine
  * cuda toolkit module name changed. The ICON config file needs to be adapted.
  * Jonas will introduce a patch in spack-c2sm's icon package description and a task in GH to remove the patch when we go to config-less ICON package description.
* Compiler update on Daint
  * Icontools has a problem with HDF5 with CCE 14
  * We let Will test the branch. Then decide on further actions.
* Write lock timeouts
  * Doesn't happen so often now.
  * We ask CSCS for a solution. Xavier is raising this in exclaim.

# 2022.09.20
Participants: Jonas, Dominic
* Spack v0.18
  * finalize serialbox package. With spack v0.18.1 we're going to use the official serialbox package if possible. Dominic is trying out if adding and removing a c2sm-specific overload works.
  * No news on the write lock problem from CSCS. We discussed several options to mitigate the problem. We think any of them is worth it.
# 2022.09.06
Participants: Carlos, Jonas, Dominic
* PR testing
  * It's slow. `launch jenkins all` takes over 4h
  * Write lock timeouts are annoying! [#512](https://github.com/C2SM/spack-c2sm/issues/512)
  * It's got room for parallelization [#533](https://github.com/C2SM/spack-c2sm/issues/533)
  * Ideas:
    * Put Jenkins instance and installs into user/local folder, not scratch (Dominic looks up how it's working atm)
    * Ask CSCS for help (Buildah uses this https://user.cscs.ch/tools/containers/buildah/. Jonas opens ticket)
    * Increase timeout threshold (Dominic creates PR experiment. Should this work, it's only a temporary fix!)
* Quick overview about icon testing
  * There's a test script in icon-exclaim now. Jonas will pass that info to icon-nwp, so they may reuse it.
* Spack monthly will be run on 7th September.

# 2022.08.22
Participants: Xavier, Dominic
* [Switches address scheme to 'ssh://'. #526](https://github.com/C2SM/spack-c2sm/pull/526)
* Progress update on v0.18.1

# 2022.07.12
* Update from discussion with CSCS about Balfrin/Tasna
  * CSCS will provide software stacks via spack, either with a spack upstream or a config file
  * We're designing ways to work with binary mirrors and environments
* Automated merge #494
  * Weekly plan collects configs on Dom and pushes to a branch. Then manual merge happens.
  * spack jenkins plan runs on Dom, concats the yamls, runs tests for icon, cosmo, int2lm, and upon success pushes to branch.
  * #494 would make merging to master automatic.
  * We decided to merge by hand, to keep the safety of a human in place. Everything else can be automatized, like creating the PR.
* Serialbox' new package was merged #486
  * The new version is now very close to the official package
* Documentation for icon
  * Xavier updating icon-cscs to icon-nwp, and also the tests in test_spack.py
* Spack environments
  * To keep users from getting updates of underlying packages they should start using environments.
  * We're going to introduce one into ICON and collaborate with Jonas to test it.
  * The new workflow could be introduced with a Daint upgrade. Possibly the one in September.
# 2022.06.28
* Parallel PR tests
  * When testing spack PRs in parallel (mostly on Daint), we get "Error: Timed out waiting for a write lock.". We suspect this has something to do with [`db_lock_timeout: 20` in config.yaml](https://github.com/C2SM/spack-c2sm/blob/5a5339fce649c65d0ab2fd5904840331eb159440/sysconfigs/daint/config.yaml#L15). We try to set it to default, 120. If this doesn't help, Jonas implemented an approach to randomly delay tests. It surely helps.
* Spack tests
  * There's `spack test run <spec>` which would run tests on installed packages. We could do this for cosmo by caching the files needed for testing, namely "repo/test" and "repo/ACC/test". The caching mechanism is from spack itself. Dominic is doing a short test with this, it should be rather simple to implement. It would solve #238 and maybe help with the parallel tests.
* Binary mirror
  * No noteworthy progress yet.
# 2022.06.14
* Binary mirror
  * Dominic is setting up a prototype
* Serialbox
  * According to Hannes Serialbox can be compiled with gcc and with nvhpc
  * For now we decided to compile everything with one compiler to mitigate the problem
  * Making the Fortran unit tests run a different problem
  * We should loop Serialbox through Hannes
* Issues
  * Done

# 2022.05.31
Minutes:
* Icon + Spack
  * if --ignore-dependencies fails, send mail and recompile without --ignore-dependencies
* Piz Daint upgrade
  * Well done, Jonas!

# 2022.05.03
Minutes:
* Serialbox
  * Packages have hard-coded compilers. This was needed for a shortcoming of spack. Environments should solve this.
  * This is incompatible with automatically detecting stuff on Dom.
  * We have a PR that makes it work with nvhpc, not on Tsa where there is pgi.
  * Icon, Cosmo and Dycore depend on Serialbox.
  * Jonas will prepare something that can be tested on Tsa. Pgi compilation of Serialbox on Tsa.
* Icon status on spack
  * +dace and +rttov are already a PR
* Srun on Daint
  * postponed
* Upcoming Daint upgrade
  * We need a dedicated meeting for the problem with Serialbox
  * We need a meeting shortly before and after the upgrade

# 2022.04.19
Minutes:
* Update Dom testing
  * key things remain manually (config yaml file containing cuda compiler and cmake%GCC)
  * update in spack is comming in soon
* Srun on Daint
  * Dominic has on it's todo list to ask CSCS how we should do CI/CD on compute nodes if there's no git on them.
* Muttler and Manali are the vClusters on Alps, we need to manage how close they are to one another.
# 2022.04.05
### Past
* Bugfix: cosmo tests didn't run with cppdycore
  * cause: Python arg/list problem
* Add and Revert "Removes 'CSCS_APPS_PATH'"
  * cause: Icon PR-test deactivated on Tsa
* Srun one level down
  * level in the call stack
  * launch jenkins [--upstream] [--exclusive] **[--tsa] [--daint]** ...
  * archiveArtifacts artifacts: '*.log', allowEmptyArchive: true
* Adds cosmo dycore tests
  * self.Srun('spack install cosmo-dycore ...')
  * self.Run('spack install --test=root cosmo-dycore ...')
* Adds more icon tests
  * 'spack install icon@nwp ...' cpu+gpu Tsa+Daint
  * 'spack **-i** dev-build ...' cpu+gpu Tsa+Daint
### Present
* Icon dev-build **-i** in the Quick Start
  * prevents us from wasting compute resources, but offloads testing the cache to the users
  * Dominic proposes to have a machine check for the cache and then remove the -i from the Quick Start.
  * If the cache is missing we are informed asap and the users can continue to work, slower though.
  * Postponed to next meeting with Xavier and Elsa.
* Add 'srun' for Daint
  * prepend 'spack fetch' to every test
  * Is it worth it?
  * Dominic discusses this with CSCS. (Don't use login nodes to compile and don't use git on compute nodes, doesn't work)
* jasper linking for int2lm and cosmo
  * why isn't jasper a dep, but we link against ljasper
  * linking problems in container
  * Jonas is going to play around with static linking and linker options.
* How does MCH plan to test icon exclaim?
  * MCH plans to have a GitHub mirror of icon-NWP
  * Once this is done, MCH is going to add a Jenkins plan for it
  * The prob-test is the test suite
  * This needs a meeting with Jonas, Michael, David, Will, Carlos, Xavier, Mauro, CSCS. (Carlos will start that)
* Failing dev-build of cosmo
  * Dominic will review, Xavier will estimate.
# 2022.02.08
Minutes:
* Daint upgrade
  * The root problem was in the modules. Prg-env nvidia is incomplete. A library runpath points to inexisting. Fixing it will involve cray.
  * We need a ticket to make information public, also for Will to read up.
  * runpath has priority over rpath
  * The ticket that requested configs from CSCS was answered in Feb.
  * Status Quo
    * pgi 21.3 is correct and used for icon
    * pgi 21.5 is broken but works for cosmo
* Responsibilities:
  * C2SM takes care of Daint.
  * MCH takes care of Tsa, and later Alps and Cosmo on Alps.
  * Who tests Icon on Dom?
  * We need a meeting with Carlos, Xavier and Will for this. Carlos will start this and figure out who's responsible for what and negotiate enough time to test ahead for upgrades.
* Spack testing:
  * Dominic will figure out a way how to test the workflow with "spack load"

# 2022.01.25
Minutes:
* PR [#377](https://github.com/C2SM/spack-c2sm/pull/377) FIX: v0.17.0 to v0.17.1
  * [Release notes](https://github.com/spack/spack/releases/tag/v0.17.1)
  * Let's postpone it to next meeting!
* Version detection [#371](https://github.com/C2SM/spack-c2sm/pull/371) (Users need to adapt `spack installcosmo cosmo@` `apn_` `5.08.mch.1.0.p3%pgi cosmo_target=cpu ~cppdycore`)
  * Add comments on that in the package descriptions! (Dominic)
* Documentation rendering
  * Ask Carlos if he puts in a veto!
  * Merge it!
* Update to Clingo
  * We run into a known problem of Clingo. Spack devs are working on it. So we can just wait.
  * #364 should also solve this problem.
* Should we use spack develop environement instead of spack dev-build? #364
  * Maybe, but for us it's not urgent.

# 2022.01.11
Minutes:
- Slack channels for users to find help
  * C2SM people ask for help through email support at c2sm
  * There's a spack channel in ICON-GPU workspace (Jonas, Elasa and Xavier monitor this)
  * If local support can't fix, or problem is big, we shall put it in a GitHub issues. We shall propagate issues to other channels when we think it's worth it.
- sort out jenkins plans (to prevent race conditions)
  * We observed weird behavior, probably related to race conditions. Plans turn red in the night and green after restart. In the middle of a compilation files are not found.
  * There's an option for plans to wait on other plans.
  * Elsa recalls there's a plug-in for a graphical overview. She'll search for it and report in the #slack. (#374)
  * Dominic opens an issue in spack-c2sm to report all issues with jenkins plans we think happen because of race conditions, so we have an overview of the impact they cause. (#375)
- Resumé of last update
  * C2SM and APNC users had a good experience in general
  * Jonas set up an isolated spack instance so they were able to run through the night.
  * There's a jenkins plan to install all the dependencies to the admin spack instance and the build-bot was installing without creating dependencies, so it failed.
- New nvhpc compilers + icon, status
  * "introduce new, move users, (eventually remove old)" should work.
  * Elsa is working on it.
- PR "ADD: terra-standalone package #155" is over a year old
  * Xavier will ping Jean-Marie about it.
- PR "remove osm #308" is getting old
  * Dominic will ping Carlos about it.

# 2021.11.30
Minutes:
- Icon spack
  * The new claw driver is causing problems. There are two wrappers and buildbot is using both. PGI is the currently used one. Cosmo doesn't use claw on daint, because claw is not maintained. (Xavier and Elsa will investigate offline)
- Failing cosmo plan on daint
  * cray libc is not compatible with pgi.
- More Jenkins workers? (re-discuss in 2 weeks)
  * CSCS asked us to lower to 6.
- Are we lacking a communication channel with all users?
  * Spack v0.17.0 (clean all installs and caches) [#317](https://github.com/C2SM/spack-c2sm/pull/317)
  * Consistent naming for packages with several git-repos (migration) [#339](https://github.com/C2SM/spack-c2sm/pull/339)
  * There is a mailing list at C2SM that reaches technical persons. There's a slack at C2SM where everyone is in except EMPA.
  * To inform users we will post on MCH slack and use the mailing list of C2SM.
- Should we add `--test=root` to all install tests? [#331](https://github.com/C2SM/spack-c2sm/issues/331)
  * is maybe different in v0.17.0
  * only put it where it fits not everywhere. cosmo + int2lm atm.
- Eccodes is only used implicit. We should therefore only test it implicitly, right? [#332](https://github.com/C2SM/spack-c2sm/issues/332)
  * serialbox and claw has a similar behavior, but it's our software.


# 2021.11.16
- Review, PR, add Dominic to all review - 
- PR testing almost ready : move ahead, merge and communicate 
- dependency issues on daint / ICON / buildbot
  * On daint buildbot always rebuild claw, eccodes, serialbox, ...
  * Elsa introduced architecture, but did not solve the issue
  * force people not to rebuild anything
  * add the -i in the icon build documentation
  * long run implement --ignore-dependencies in devbuildcosmo
- pep8 formating : Dominic will review and merge if ok
- cosmo-eccodes-ressouce: we can make it public, Xavier will do it
- new spack version : 
   * version 0.17 working but only with the old concretizer . Issue with dependecies taking the wrong compiler, take the gcc for mpi.
   * need to create a clean PR for this only
   * run the new testing before merge, wait a week to integrate more tests. Need to test the release pipeline.
- do we need a devbuildicon ?


# 2021.10.07
- Security Update issue
Tsa update : change java path. Even small security update need to be tested. Need to run spack monthly when there is a security update.
- Need to have an option for the spack PR and spack Test to not use the upstream
- Spack monthly : no more backup
- What about import in package : use explicit list
- Spack update: new release, not tested yet
- Spack for ICON : config wrapper ready for spack on daint. Further plan to make it more configurable.
- New time for meeting : Tuesday 13:30



# 2021.09.30

- Design testing:
Using jenkins file (see slides Dominic). We go for this design. Spack dev should review the test list.
- Spack workflow, to load env , etc : try to merge doc from MCH and C2Sm regarindg spack usage. Suggestion use spack load before submitting the slurm script


# 2021.09.09
- Spack upgrade : still waiting for new release with bug fix
- gcc is now default
- spack monthly triggers now spack daily (to avoid having no instance on a system)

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

# 2021.06.17
* Admin rights
Give admin to Jonas.
Always change with PR.
If not affecting production, just any review
If affecting MCH production Carlos or Xavier should review
* Migration to C2SM organization : Monday 21.6, spack-c2sm
Xavier: check implication or rename move if possible to have limited impact on the user in a first step.
* COSMO spack, dycore testing
Dycore is not tested on daint. Serial is not working on daint.
All plan use either installcosmo or devbuildcosmo. 

# 2021.06.03
* Daint plan
* Migration to C2SM
   - Move to C2SM can be started
* COSMO Jenkins not working

* Serialization is broken
* Discussion of bugfix for installcosmo/devbuildcosmo
  - Run testsuite on Jenkins, with Spack branch
* Admin instance, normal instance
  - Admin instance for Jenkins user, installing into project -> installpath is set to project
  - Put documentation on IO-pages,
  - project is not writable on project, therefore testsuite could not run in admin-instance

# 2021.04.22

* spack load with cosmo issue and cosmo performance benchmarks
  spack load is not very reliable. Workaround is to serialize the environment in a bash script from python and load it when calling.
  xavier will try using directly a hash (we dont know that will change the behaviour).
  For now we go with workaround. Create a spack command that writes down the env. 
* update of spack version
  two files (indices, and something else) that should go in the cache (and not the instance). Spack moved them into the misc of the cache.

* cosmo and dependency problems
  Giacomo got reviews from Carlos & Ben. Adding to the original idea the functionality to use spack.yaml format. Suggestion was also to change order of precedence to put the user version before the yaml. For the rest of comments, we can keep it as it is and improve it later.

* spack config of daint (maintain and remove unnecessary modules)
  what can I delete ? try for now to extend what Victor provide, if that does not work Jonas will remove options. 

* spack on dom
  we have a config script that works. We need to add a new host in jenkins for the spack instance. Jonas will add it to jenkins to spack_daily and spack_monthly. Jonas will maintain dom & daint.

* proposal for new documentation
  Jonas asking for feedback on the doc structure. We will have a look it

# 2021.04.03
* cosmo dependencies
use the internal spack yaml format from Giacomo
for the rest : use Carlos PR proposal
spack yaml configuration will be in the package.
unified devbuildcosmo and installcosmo to use the yaml spec for the default dependencies (eccodes, claw)
Note this will change the behaviour spack install cosmo - need to inform user to use installcosmo - if possible protect it with an error
Implementation timeline : 
Giacomo will add spack yaml to Carlos PR.
* new task : add autodiscovery to the package we own
* doc page : merge after Jonas try to fix the typo
* review other issues
Next meeting : 22.04.2021 13:30


# 2021.03.24
* cray-libsci not compatible with pgi 20.1.1. We create an issue to investigate, we dont know yet where the problem is coming from.
* build dependencies with spack: we take one more week to investigate and decide.
* dom: work in progress. Jonas is working with CSCS to provide help and support for maintaining Dom

# 2021.03.18

- Aim of the spack team, how do we work  
  * Share knowledge about spack and discuss issues  
  * Take design choices, and improve the implementation, architecture  
  * Make sure we don't grow spack organically
  * Define priorities
  * Regular meeting (every 2 weeks at the start), put point in the agenda ahead of time if possible - open to any user
  * Need a coordinator : Xavier ( 3 month )
  * Improve documentation
  * Error can be reported on spack slack channels
  * Issues should be open in the repo, priority will be managed with the project
- need a licence : MIT
- Collect documentation for spack
  * Currently : C2SM wiki - MeteoSwiss APN devops - in spack MCH
  * => Use github documentation page + Readme / without hand compilation : Carlos
- where do we put the repo
  * move to MeteoSwiss : spack-XX or C2SM : spack-c2sm / C2SM org . Jonas will investigate.
- Cosmo releases
  * short term solution  : create cosmo-c2sm package
  * create an issue, look for the best spack way : https://github.com/MeteoSwiss-APN/spack-mch/issues/180
  * all : test and discuss the branch. 
  * note : the dycore problem will be the same with ICON - good solution required.
  * we could contribute to spack
- spack on dom
  * go for it, try to involve cscs in the maintenance of the system.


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
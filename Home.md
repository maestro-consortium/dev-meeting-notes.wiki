# Welcome to the Maestro coredevs meetings wiki!

Coredevs for the software of Maestro are meeting on a weekly basis to share news, discuss technical topics, and review pending PRs. Below are the notes of these meetings.


## 2025-05-05

### News

 - [name=Pierre-Guillaume] Inria's workshop on software for robotics moved to September (to avoid conflict with 2rm workshop)

### Technical discussions

 - [name=Pierre-Guillaume] As a reminder, the agenda has no more "wip" PRs
 - [name=Pierre-Guillaume] Discuss on preparing roadmaps for the different software (identifying new features planned, defining a release process)
     - should we have a roadmap written somewhere, so that users know what will happen, updated twice a year ?
         - Do this for 3 projects first (pinocchio, coal, aligator) to see if it works
         - research projects may be difficult? 
             - nobody full-time 
             - research opportunities change priorities and hard to predict the outcome
         - We try and see
     - Can we have monthly release ?
         - Is it desirable? 
         - what about hard deadline ? 
             - try more like a prediction/objective but no guarantees (especially manpower)
         - timing of pinocchio3
             - took a long time, was announced way before but postponned
     - How is SOFA doing?
         - example of [bi-annual roadmap](https://www.sofa-framework.org/consortium/roadmap/)
         - feedback: content/how to do has changed overtime since it was done periodically 
         - overall, it eases the technical governance
 - [name=Joris] Remove CLA in proxsuite ?
     - Why a CLA (Contributor License Agreements) needed in ProxSuite
     - Confirm to whom the rights are assigned (unclear). Valid CLA? 
     - it seems we have added it because osqp had a similar cla: https://gist.github.com/jcarpent/67dfb0cbcc4a1a4ed0d8dea190af9d08 (written on top "adapted from osqp")

### PR to review

#### COAL-LIBRARY/COAL

- [#702 [cmake] Remove superfluous call to `FINDPYTHON`](https://github.com/coal-library/coal/pull/702)
   - created 3 days ago, updated 3 days ago
   - ref. https://github.com/coal-library/coal/commit/041ac9f3ad90a0fe564774233e665831e9ce8a84
   - better to avoid transitive dependency ?
   - ref. https://cmake.org/cmake/help/latest/module/FindPythonInterp.html :`PYTHON_EXECUTABLE`
   - CAPS for variables
   - Related to: https://github.com/jrl-umi3218/jrl-cmakemodules/pull/761

#### STACK-OF-TASKS/EIGENPY


#### STACK-OF-TASKS/PINOCCHIO

- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - created 227 days ago, updated 25 days ago
- [#2672 flake.lock: Update](https://github.com/stack-of-tasks/pinocchio/pull/2672)
   - created 0 days ago, updated 0 days ago
   - merged

#### SIMPLE-ROBOTICS/ALIGATOR


#### SIMPLE-ROBOTICS/PROXSUITE

- [#387 [WIP] OSQP](https://github.com/Simple-Robotics/proxsuite/pull/387)
   - created 47 days ago, updated 34 days ago
- [#397 Allow users-defined `THROW_PRETTY` and `CHECK_ARGUMENT_SIZE` macros](https://github.com/Simple-Robotics/proxsuite/pull/397)
   - created 5 days ago, updated 5 days ago
   - to close since author does not respond, may be reopened later (may be related to CLA taking a lot of time to validate)

#### SIMPLE-ROBOTICS/CANDLEWICK


### PR merged within the week

#### COAL-LIBRARY/COAL

- [#699 Fix autodoc inner class](https://github.com/coal-library/coal/pull/699)
   - created 7 days ago
   - issue with generating the inner class prototype from the xml.
   - Alternative: 
       - https://robotpy.github.io/cxxheaderparser/
       - https://pypi.org/project/doxmlparser/ (in-tree doxygen)
- [#700 Dont update master](https://github.com/coal-library/coal/pull/700)
   - created 6 days ago
- [#701 Update pixi lockfile](https://github.com/coal-library/coal/pull/701)
   - created 4 days ago

#### STACK-OF-TASKS/EIGENPY

- [#547 Use devel as default branch](https://github.com/stack-of-tasks/eigenpy/pull/547)
   - created 6 days ago
- [#549 Update pixi lockfile](https://github.com/stack-of-tasks/eigenpy/pull/549)
   - created 4 days ago
- [#551 flake.lock: Update](https://github.com/stack-of-tasks/eigenpy/pull/551)
   - created 2 days ago

#### STACK-OF-TASKS/PINOCCHIO

- [#2665 build(deps): bump ros-industrial/industrial_ci from cfe5c929f7dbb0374c01bc26821ec8eb72f6d4e8 to 16472786c1ffc53596007da4318db98d1f677933](https://github.com/stack-of-tasks/pinocchio/pull/2665)
   - created 7 days ago
- [#2666 Change default branch](https://github.com/stack-of-tasks/pinocchio/pull/2666)
   - created 6 days ago
- [#2668 Implement `captureImage` for Panda3D visualizer](https://github.com/stack-of-tasks/pinocchio/pull/2668)
   - created 5 days ago
- [#2671 Update pixi lockfile](https://github.com/stack-of-tasks/pinocchio/pull/2671)
   - created 4 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#297 Change work in progress branch](https://github.com/Simple-Robotics/aligator/pull/297)
   - created 6 days ago
- [#298 Add CMake macro `aligator_create_python_extension()` to export](https://github.com/Simple-Robotics/aligator/pull/298)
   - created 6 days ago
- [#299 Merge expose-stage-data.cpp into expose-stage.cpp](https://github.com/Simple-Robotics/aligator/pull/299)
   - created 5 days ago
- [#300 [gar] Add `LqrProblemTpl::isApprox()` and helper `lqrKnotsSameDim`, check dimensions in `LqrKnotTpl::isApprox()`](https://github.com/Simple-Robotics/aligator/pull/300)
   - created 5 days ago
- [#301 [gar] Add fwd header, rename `{ riccati-impl.hpp => riccati-kernel.hpp }`](https://github.com/Simple-Robotics/aligator/pull/301)
   - created 5 days ago
- [#304 [python] make BlkMatrixPythonVisitor an incomplete type when template argument is wrong](https://github.com/Simple-Robotics/aligator/pull/304)
   - created 5 days ago
- [#305 .gersemirc : add bench dir](https://github.com/Simple-Robotics/aligator/pull/305)
   - created 5 days ago
- [#306 Update pixi lockfile](https://github.com/Simple-Robotics/aligator/pull/306)
   - created 4 days ago
- [#243 Add memory allocator support for LQ subproblem types, merge `gar` into main aligator library, slight refactor of `DenseRiccatiSolver`](https://github.com/Simple-Robotics/aligator/pull/243)
   - created 185 days ago
- [#307 Officially remove support for Pinocchio 2, require Pinocchio >= 3.4](https://github.com/Simple-Robotics/aligator/pull/307)
   - created 3 days ago

#### SIMPLE-ROBOTICS/PROXSUITE

- [#395 Use devel as default branch](https://github.com/Simple-Robotics/proxsuite/pull/395)
   - created 6 days ago

#### SIMPLE-ROBOTICS/PROXSUITE-NLP

- [#130 Update pixi lockfile](https://github.com/Simple-Robotics/proxsuite-nlp/pull/130)
   - created 4 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#10 Add equivalent to eigenpy::register_symbolic_link_to_registered_type](https://github.com/Simple-Robotics/nanoeigenpy/pull/10)
   - created 20 days ago

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#39 determine Python API's default shader path at runtime using relative path](https://github.com/Simple-Robotics/candlewick/pull/39)
   - created 8 days ago
- [#40 Remove std::optional for `Visualizer::debugScene`, initialize in ctor](https://github.com/Simple-Robotics/candlewick/pull/40)
   - created 7 days ago
- [#41 Remove print statement in `__init__.py`](https://github.com/Simple-Robotics/candlewick/pull/41)
   - created 7 days ago
- [#42 Add pixi lockfile update workflow](https://github.com/Simple-Robotics/candlewick/pull/42)
   - created 7 days ago
- [#43 [python] Fix `Visualizer` getters for Pinocchio 3.5.0](https://github.com/Simple-Robotics/candlewick/pull/43)
   - created 7 days ago
- [#44 Fix shader paths again](https://github.com/Simple-Robotics/candlewick/pull/44)
   - created 6 days ago

## 2025-04-28

### News

 - [name=Joris Vaillant] Inria TechDays on Robotics on June 18th/19th ? Conflict with CNRS 2rm TechDays. Ask to postpone

### Technical discussions

 - [name=Joris Vaillant] Ubuntu 20.04 no more available in Github Actions
 - [name=Pierre-Guillaume] CoreDevs meeting organisation. Stop showing WIP PRs from now on


### PR to review

#### COAL-LIBRARY/COAL

- [#527 Hide qhullcpp symbol](https://github.com/coal-library/coal/pull/527)
   - created 445 days ago, updated 46 days ago, **pr status wip**
- [#658 add BUILD_ONLY_PYTHON_INTERFACE option](https://github.com/coal-library/coal/pull/658)
   - created 71 days ago, updated 49 days ago, **pr status wip**
- [#659 Introduce next-generation Python bindings using `nanobind`](https://github.com/coal-library/coal/pull/659)
   - created 67 days ago, updated 6 days ago, **pr status wip**
- [#660 Split python build into a specific sub project](https://github.com/coal-library/coal/pull/660)
   - created 65 days ago, updated 30 days ago, **pr status wip**

#### STACK-OF-TASKS/EIGENPY

- [#370 example: custom numeric type](https://github.com/stack-of-tasks/eigenpy/pull/370)
   - created 708 days ago, updated 49 days ago, **pr status wip**

#### STACK-OF-TASKS/PINOCCHIO

- [#2411 Momentum regressor](https://github.com/stack-of-tasks/pinocchio/pull/2411)
   - created 228 days ago, updated 39 days ago, **pr status wip**
- [#2421 Passivity-based RNEA Algorithms](https://github.com/stack-of-tasks/pinocchio/pull/2421)
   - created 220 days ago, updated 18 days ago, **pr status to review**
- [#2551 Implement Eigen-like expression templates for spatial algebra computations](https://github.com/stack-of-tasks/pinocchio/pull/2551)
   - created 106 days ago, updated 49 days ago, **pr status wip**
- [#2572 New header convention](https://github.com/stack-of-tasks/pinocchio/pull/2572)
   - created 73 days ago, updated 49 days ago, **pr status wip**
- [#2576 [cmake] Change formatting of listfiles to use gersemi, remove cmake-format](https://github.com/stack-of-tasks/pinocchio/pull/2576)
   - created 72 days ago, updated 49 days ago, **pr status wip**
- [#2652 Update mjcf parser](https://github.com/stack-of-tasks/pinocchio/pull/2652)
   - created 9 days ago, updated 9 days ago
   - this will soon get merged in devel, this PR should be closed once explanations are given to the contributor
   - To be closed
- [#2654 [WIP] Introduce the next-generation of Python bindings using nanobind](https://github.com/stack-of-tasks/pinocchio/pull/2654)
   - created 8 days ago, updated 6 days ago
   - Will be closed soon (rather introduced on topic-simulation)
- [#2664 Introducing model graph](https://github.com/stack-of-tasks/pinocchio/pull/2664)
   - created 3 days ago, updated 3 days ago
   - define the model as intermediate graph structures
   - back to wip
- [#2665 build(deps): bump ros-industrial/industrial_ci from cfe5c929f7dbb0374c01bc26821ec8eb72f6d4e8 to 16472786c1ffc53596007da4318db98d1f677933](https://github.com/stack-of-tasks/pinocchio/pull/2665)
   - created 0 days ago, updated 0 days ago
   - merged

#### SIMPLE-ROBOTICS/ALIGATOR

- [#243 Add memory allocator support for LQ subproblem types, merge `gar` into main aligator library, slight refactor of `DenseRiccatiSolver`](https://github.com/Simple-Robotics/aligator/pull/243)
   - created 175 days ago, updated 1 days ago, **pr status wip**

#### SIMPLE-ROBOTICS/PROXSUITE

- [#387 [WIP] OSQP](https://github.com/Simple-Robotics/proxsuite/pull/387)
   - created 37 days ago, updated 24 days ago, **pr status to review**
   - Lucas will discuss with Justin
- [#393 Allow users to provide their own THROW_PRETTY and CHECK_ARGUMENT_SIZE macros](https://github.com/Simple-Robotics/proxsuite/pull/393)
   - created 5 days ago, updated 3 days ago
   - Ping the contributor (use max instead of infinity)

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#10 Add equivalent to eigenpy::register_symbolic_link_to_registered_type](https://github.com/Simple-Robotics/nanoeigenpy/pull/10)
   - created 10 days ago, updated 10 days ago
   - reviews taken into account
   - introduce a deprecation with a date
   - possibly introduce the deprecated C++17 tag 

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#37 Add Candlewick runtime (executable)](https://github.com/Simple-Robotics/candlewick/pull/37)
   - created 15 days ago, updated 11 days ago, **pr status wip**
- [#39 determine Python API's default shader path at runtime using relative path](https://github.com/Simple-Robotics/candlewick/pull/39)
   - created 1 days ago, updated 1 days ago
   - merged

### PR merged within the past 2 weeks



#### COAL-LIBRARY/COAL

- [#693 flake.lock: Update](https://github.com/coal-library/coal/pull/693)
   - created 6 days ago
- [#682 Add support for Convex16 and Convex32](https://github.com/coal-library/coal/pull/682)
   - created 18 days ago
- [#697 Fix autodoc generation on Windows](https://github.com/coal-library/coal/pull/697)
   - created 3 days ago


#### STACK-OF-TASKS/EIGENPY

- [#546 Update C++ standard for clang-format to 11, apply updated formatting rules](https://github.com/stack-of-tasks/eigenpy/pull/546)
   - created 3 days ago
- [#545 Add user-defined literal `""_a` for `bp::arg`](https://github.com/stack-of-tasks/eigenpy/pull/545)
   - created 3 days ago


#### STACK-OF-TASKS/PINOCCHIO

- [#2646 build(deps): bump prefix-dev/setup-pixi from 0.8.4 to 0.8.5](https://github.com/stack-of-tasks/pinocchio/pull/2646)
   - created 4 days ago
- [#2648 unittest/python : add visualizer bindings visitor test, add CMake util to create C++ Python modules for tests](https://github.com/stack-of-tasks/pinocchio/pull/2648)
   - created 2 days ago
- [#2647 [python] Fix for getters in VisualizerPythonVisitor](https://github.com/stack-of-tasks/pinocchio/pull/2647)
   - created 3 days ago
- [#2658 build(deps): bump prefix-dev/setup-pixi from 0.8.5 to 0.8.8](https://github.com/stack-of-tasks/pinocchio/pull/2658)
   - created 7 days ago
- [#2657 build(deps): bump ros-industrial/industrial_ci from 3e67ec54d63496e076267392148a26229740befc to cfe5c929f7dbb0374c01bc26821ec8eb72f6d4e8](https://github.com/stack-of-tasks/pinocchio/pull/2657)
   - created 7 days ago
- [#2659 Fix custom scalar support](https://github.com/stack-of-tasks/pinocchio/pull/2659)
   - created 6 days ago

#### SIMPLE-ROBOTICS/ALIGATOR

- [#286 [pre-commit.ci] pre-commit autoupdate](https://github.com/Simple-Robotics/aligator/pull/286)
   - created 11 days ago
- [#291 Update CITATIONS.bib and CITATION.cff](https://github.com/Simple-Robotics/aligator/pull/291)
   - created 4 days ago
- [#292 Reverse sign of StateErrorResidual](https://github.com/Simple-Robotics/aligator/pull/292)
   - created 2 days ago
- [#293 macos-linux-pixi workflow: change branch rules](https://github.com/Simple-Robotics/aligator/pull/293)
   - created 2 days ago
- [#294 Fix segfault in `FrameCollisionResidual`, add corresponding test in `test_frames.py`](https://github.com/Simple-Robotics/aligator/pull/294)
   - created 2 days ago

#### SIMPLE-ROBOTICS/PROXSUITE-NLP

- [#129 [pre-commit.ci] pre-commit autoupdate](https://github.com/Simple-Robotics/proxsuite-nlp/pull/129)
   - created 11 days ago

#### SIMPLE-ROBOTICS/CANDLEWICK

- [#38 Add second constructor to `RobotScene`, streamline `Visualizer`](https://github.com/Simple-Robotics/candlewick/pull/38)
   - created 7 days ago

#### SIMPLE-ROBOTICS/NANOEIGENPY

- [#11 Fix Windows installation issue](https://github.com/Simple-Robotics/nanoeigenpy/pull/11)
   - created 3 days ago

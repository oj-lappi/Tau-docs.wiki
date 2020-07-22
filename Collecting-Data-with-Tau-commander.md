The tau cli
-----------

The interface to tau commander is the cli ```tau```. 

```tau``` works a lot like ```git```, with subcommands taking care of specific tasks. In addition to this ```tau``` will often guess what you want to do based on context.

These two guides should give a good introduction to tau commander:

 - <http://taucommander.paratools.com/wp-content/uploads/sites/2/2017/04/An-Introductory-User-Guide-to-Tau-Commander-v6.pdf>
 - <http://taucommander.paratools.com/wp-content/uploads/sites/2/2017/04/Tau-Commander-User-Part-II-ver-0.7.pdf>

Essentially, to start a tau project we run ```tau init``` in our software project directory with some flags telling tau what to measure.
Just like ```git init``` creates .git, this will create a .tau directory which stores config and data for tau.

E.g. ```tau init --mpi T --cuda T``` will create a tau configuration which can collect MPI and CUDA data.

The tau dashboard will show up once you have run ```tau init```, you can always look at the dashboard by running ```tau dash```.
The dashboard shows the context of tau at any moment, what data has been collected, which experiment has been selected, what data the measurements collect and how (sampling/source instrumentation/compiler instrumentation), and whether they are profiling or tracing.

Example dashboard:
```
== Project Configuration (/users/lappiosk/ast_work/astaroth/.tau/project.json) =========================================================================================================================================================================

+----------+--------------+--------------+--------------------------------------------------------------+---------------+
|   Name   |   Targets    | Applications |                         Measurements                         | # Experiments |
+==========+==============+==============+==============================================================+===============+
| astaroth | puhti-login2 |   astaroth   | baseline, sample, profile, source-inst, compiler-inst, trace |       1       |
+----------+--------------+--------------+--------------------------------------------------------------+---------------+

== Targets in project 'astaroth' =======================================================================================================================================================================================================================

+--------------+---------+-----------+----------------+---------------+-----------------+
|     Name     | Host OS | Host Arch | Host Compilers | MPI Compilers | SHMEM Compilers |
+==============+=========+===========+================+===============+=================+
| puhti-login2 |  Linux  |  x86_64   |      GNU       |    System     |    OpenSHMEM    |
+--------------+---------+-----------+----------------+---------------+-----------------+

== Applications in project 'astaroth' ==================================================================================================================================================================================================================

+----------+---------+--------+----------+-----+-----+------+--------+-------+-----+
|   Name   | Linkage | OpenMP | Pthreads | TBB | MPI | CUDA | OpenCL | SHMEM | MPC |
+==========+=========+========+==========+=====+=====+======+========+=======+=====+
| astaroth | dynamic |   No   |    No    | No  | Yes | Yes  |   No   |  No   | No  |
+----------+---------+--------+----------+-----+-----+------+--------+-------+-----+

== Measurements in project 'astaroth' ==================================================================================================================================================================================================================

+---------------+---------+-------+--------+--------------+----------------+--------+------+-----+-----+-------+
|     Name      | Profile | Trace | Sample | Source Inst. | Compiler Inst. | OpenMP | CUDA | I/O | MPI | SHMEM |
+===============+=========+=======+========+==============+================+========+======+=====+=====+=======+
|      baseline |   tau   | none  |   No   |    never     |     never      | ignore |  No  | No  | No  |  No   |
+---------------+---------+-------+--------+--------------+----------------+--------+------+-----+-----+-------+
|        sample |   tau   | none  |  Yes   |    never     |     never      | ignore | Yes  | No  | Yes |  No   |
+---------------+---------+-------+--------+--------------+----------------+--------+------+-----+-----+-------+
|       profile |   tau   | none  |   No   |  automatic   |    fallback    | ignore | Yes  | No  | Yes |  No   |
+---------------+---------+-------+--------+--------------+----------------+--------+------+-----+-----+-------+
|   source-inst |   tau   | none  |   No   |  automatic   |     never      | ignore | Yes  | No  | Yes |  No   |
+---------------+---------+-------+--------+--------------+----------------+--------+------+-----+-----+-------+
| compiler-inst |   tau   | none  |   No   |    never     |     always     | ignore | Yes  | No  | Yes |  No   |
+---------------+---------+-------+--------+--------------+----------------+--------+------+-----+-----+-------+
|         trace |  none   | otf2  |   No   |  automatic   |    fallback    | ignore | Yes  | No  | Yes |  No   |
+---------------+---------+-------+--------+--------------+----------------+--------+------+-----+-----+-------+

== Experiments in project 'astaroth' ===================================================================================================================================================================================================================

+------------------------------+--------+-----------+--------------+-------------+-------------+---------------+---------------------------------+
|             Name             | Trials | Data Size |    Target    | Application | Measurement | Record Output |          TAU Makefile           |
+==============================+========+===========+==============+=============+=============+===============+=================================+
| puhti-login2-astaroth-sample |   0    |   0.0B    | puhti-login2 |  astaroth   |   sample    |       0       | Makefile.tau-c5306262-mpi-cupti |
+------------------------------+--------+-----------+--------------+-------------+-------------+---------------+---------------------------------+

Selected Experiment: puhti-login2-astaroth-sample
```

The results
-----------

The results of the trials will be recorded in .tau/[project]/[experiment]/[trial id]

Trials will get consecutive numeric ids starting with 0.

After the results are in, it is time to start analysing them. Move the files to your local machine and move over to "Analysing the results"

***

Running experiments: Profiles
=============================

Sampling a profile
------------------

Sampling is the default mode of tau commander (or the measurement of the default selected experiment), which needs no instrumentation. Tau will simply sample data from the hardware to figure out what the program is doing at what particular time. Sampling has the least overhead, and requires the least work to implement. This default experiment will only measure the wallclock time.

To sample a locally run program, simply prefix whatever executable you are using with ```tau```.
To sample a scheduled/distributed program, prefix the runner command with ```tau```.

Running the above commands will create one *trial* of the *experiment* (puhti-login2-astaroth-sample) with the *measure* (sample) you just ran.


### Running a trial

An example of a sampling run using SLURM is presented below. I haven't gotten batch-jobs to work yet, so use screen or tmux to keep the terminal alive and keep all the runs in one place.

```
$tmux new-session -s tau_session
$tau init --mpi T --cuda T
...
[lots of output]
...
$cd build                                           #or wherever your binaries are
$tau srun -n 4 -N 1 ./binaryfile                    #Note that tau needs to see an executable file, so you need the ./
```

***

Source instrumentation
----------------------

To collect data using source instrumentation, we need to change experiment and change the build process minimally.

Just as before, if you haven't already, run ```tau init``` to create the project. If you've already run some samples, you can use the same project

Now select the _source-inst_ experiment

```
tau select source-inst
```

What happens after this depends on your build process.

Tau will instrument your source code using preprocessors to compilers. This happens either by using the tau cli as a wrapper, "tau gcc" or by using scripts like "tau_gcc" which do the wrapping if your build tool doesn't like a space in the compiler command.

These wrappers are found in .tau/bin/<target>

The <target> is automatically set to your computers name, but can be changed I believe when running ```tau init```.

It is recommended yo set --disable-dependency-tracking in automake

### No build process

Simply prefix your compiler with tau, e.g. 
```
tau gcc main.c
```

### Make

Change your compiler variables, e.g. 
```
$make CC="tau gcc" CXX="tau g++"
```

or change them in your makefile

_makefile_
```
CC="tau gcc"
```

### automake

Same as make

```
$./configure CC="tau gcc" CXX="tau g++"
```

### CMake

Wrap your compilers by setting the CMAKE_<lang>_COMPILER variables, either:

```
$cmake -DCMAKE_C_COMPILER=../.tau/bin/puhti-login2/tau_gcc -DCMAKE_CXX_COMPILER=../.tau/bin/puhti-login2/tau_g++
$make -j
```

or you can define an option TAU in your CMakeLists.txt and set it on

```
$cmake -DTAU=ON
$make -j
```

_CMakeLists.txt_

```
option(TAU "Use tau wrappers to add instrumentation for performance measurements" OFF)
IF (TAU)
    message(STATUS "Using tau compiler wrappers")
    find_program(CMAKE_C_COMPILER tau_gcc PATHS ${CMAKE_SOURCE_DIR}/.tau/bin/* REQUIRED)
    find_program(CMAKE_CXX_COMPILER tau_g++ PATHS ${CMAKE_SOURCE_DIR}/.tau/bin/* REQUIRED)
endif()
project(astaroth C CXX CUDA)
```

Remember to set the compilers before you call project in CMake.

### Running a profile with source instrumentation

This works exactly like for [sampling](#running-a-trial)

***

Compiler instrumentation (not used yet)
---------------------------------------

Same as source instrumentation, but can be finnicky.
I have turned this off so far (```--compiler-inst never```) because of errors, some errors I'm getting are related to Fortran components requested by MPI settings ion CMake (which I'm not sure are necessary).

***

***

Running experiments: Traces
===========================

There are two types of traces one can run: otf2 and slog2.

They are both open source formats that can be processed by other tools as well, but in general the format to tool mapping goes like:

 - otf2 = Vampir
 - slog2 = Jumpshot

Vampirs licensing is proprietary and not gratis (and has to be downloaded separately), while Jumpshot is part of the tool package TAU gives you.


A working trace (for astaroth) using slog2/Jumpshot
---------------------------------------------------

### slog2/Jumpshot

Set the trace format to slog2 and turn off compiler instrumentation:

```
tau select measurement trace
tau edit measurement trace --trace slog2
tau edit measurement trace --compiler-inst never
```

Then run your build using the tau build wrappers.

(For astaroth, I have added an option -DTAU to our CMakeLists.txt)

```
$cmake -DTAU=ON ...<other opts>... && make -j
```

Then wrap your runner with tau:

```
$tau srun -n 8 -N 2 ...<other settings>... ./program
```

If TAU likes you and the phase of the moon is right, you will get a message after the run has finished:

```
[TAU] Trial 0 produced 16 trace files.
...
[TAU] Experiment: <project>-<application>-<measurement>
[TAU] Command: srun -n 8 -N 2 ...<other settings>... ./program
[TAU] Current working directory: ...
[TAU] Data size: 264.1MiB bytes
[TAU] Elapsed seconds: 573.402123928
```

Now you can analyze the result using [Jumpshot](https://github.com/oj-lappi/Tau-docs/wiki/Analyzing-data#jumpshot).

 - Copy the files over to your local machine (where you have TAU tools installed)
 - Run the following to convert the disparate files into a single slog2 file:

```
$tau_treemerge.pl 
$tau2slog2 tau.trc tau.edf -o tau.slog2 
```

Open the slog2 file with jumpshot

```
jumpshot tau.slog2
```

(You may also need to postprocess the trace to get decent realtime clock alignment in a distributed trace.)

***

***

***
tmux is useful
==============

I like to ```ctrl-b + c``` to create new tmux windows for running multiple runs at a time.

e.g.

```ctrl-b + c``` -> ```tau srun -n 8 -N 2 ./binaryfile```

```ctrl-b + c``` -> ```tau srun -n 16 -N 4 ./binaryfile```

```ctrl-b + c``` -> ```tau srun -n 32 -N 8 ./binaryfile```

Move back and forth between tmux windows with ```ctrl-b + n``` and ```ctrl-b + p```.
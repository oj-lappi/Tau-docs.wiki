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

Sampling
--------

Sampling is the default mode of tau commander (or the measurement of the default selected experiment), which needs no instrumentation. Tau will simply sample data from the hardware to figure out what the program is doing at what particular time. Sampling has the least overhead, and requires the least work to implement.


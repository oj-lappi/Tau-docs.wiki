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

Sampling
--------

Sampling is the default mode of tau commander (or the measurement of the default selected experiment), which needs no instrumentation. Tau will simply sample data from the hardware to figure out what the program is doing at what particular time. Sampling has the least overhead, and requires the least work to implement.


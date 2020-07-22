Loading profiles into the database
==================================

If you have taudb/perfdmf configured, you can load profiles either through:

 - paraprof (GUI)
 - taudb_loadtrial (CLI)

Paraprof
--------

 - Run ```paraprof```
 - Right-click your taudb/perfdmf instance
 - Choose "Add Trial"
 - Change "Trial Type" to TAU profiles from ParaProf Packed Profile
 - Select the directory with your trial (not individual .profile files)

taudb_loadtrial
---------------

Run:
```
taudb_loadtrial -c name_of_taudb/perfdmf_conf -n "Trial name you choose"
```

E.g.
```
taudb_loadtrial -c astaroth_profiles -n baseline_bwtest_4_threads
```

ParaProf
--------

ParaProf is a utility for analysing one profile at a time.

The users manual can be found [here](https://www.cs.uoregon.edu/research/tau/docs/newguide/bk01pt02.html), and video guides can be found [here](https://www.cs.uoregon.edu/research/tau/docs.php)

As a new user, look at the video guides to test out some of the features of the program. The interface can be a little unintuitive. Most labels are right-clickable and will let you drill down into the nitty gritty. There are lots of tables, graphs, and visualizations to explore, and every one of them opens in a new window.

### Creating views for perfexplorer

If you want to use the same database for many runs, this is doable, but you will then have to organize your trials into _Views_.

Views are user-defined groupings of trials, which can be created in ParaProf. 
Views are defined by setting a number of filters.

While you can do a lot of interesting things by using filters that apply to specific parameters in the trials, I find what I most often want to do is to group my trials by which program I'm running with a certain configuration of taudb and a certain state of the source code.
The simplest way to define such a group is to:

 - Name your trials with pre- or suffixes when loading them into taudb e.g. ```taudb_loadtrial -c astaroth_profiles -n baseline_bwtest_8_threads```
 - In ParaProf, right-click your taudb config
 - Select Add View
 - Set a filter to the name (contains or begins with), e.g. ```name``` ```read as a string``` ```contains``` "baseline_bwtest"
 - Click Save

ParaProf and PerfExplorer don't refresh their view automatically, the easiest way to refresh (after adding trials or views) that I've found is to collapse and re-expand the taudb config node in the hierarchy

i.e. collapse/expand ```astaroth_profiles (jdbc:_YOUR_TAUDB_CONNECTION_HERE_)```
  

Jumpshot
--------

Jumpshot is a utility for analysing traces (timeline data). 

U of Oregon doesn't have a guide/manual for this tool.

You will have to:

 - use the tau_treemerge.pl plumbing tool to combine the disparate *.trc and *.edf files into single tau.trc and tau.edf files
 - use the tau_timecorrect plumbing tool to align the timelines that use different clocks on different nodes
 - use the tau2slog2 plumbing tool to convert the tau.edf and tau.trc files into an slog2 file

This handy script can be used, just cd to the directory where your .edf and .trc files are first:

```
#!/bin/sh
rm -f tau.trc tau.edf align.trc align.edf
tau_treemerge.pl
tau_timecorrect tau.trc tau.edf align.trc align.edf
tau2slog2 align.trc align.edf -o tau.slog2
```
You can then look at the slog2 file with ```jumpshot tau.slog2```.

NOTE: the tau_timecorrect utility is not built automatically, it depends on the TRACE macro being set in a makefile, I think you can configure this when building TAU, but I just make'd it myself.

NOTE: tau_timecorrect will only order the events so that logical time is consistent with real time, they won't balance the gaps between ranks.
So if you really want accurate time orders, you need to fix this yourself (set bandwidths between nodes to limit minimum message times).

PerfExplorer
------------

PerfExplorer can analyse multiple profiles together, and can therefore give you scalability charts, runtime breakdowns as a function of # of procs, and more.

The users manual can be found [here](https://www.cs.uoregon.edu/research/tau/docs/newguide/bk01pt03.html), and video guides can be found [here](https://www.cs.uoregon.edu/research/tau/docs.php)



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

Jumpshot
--------

Jumpshot is a utility for analysing traces (timeline data). 

U of Oregon doesn't have a guide/manual for this tool.

You will have to use the tau_treemerge.pl plumbing tool to wrangle the data into shape before using Jumpshot.
[As described here]https://www.cs.uoregon.edu/research/tau/docs/newguide/bk01ch04s03.html

PerfExplorer
------------

PerfExplorer can analyse multiple profiles together, and can therefore give you scalability charts, runtime breakdowns as a function of # of procs, and more.

The users manual can be found [here](https://www.cs.uoregon.edu/research/tau/docs/newguide/bk01pt03.html), and video guides can be found [here](https://www.cs.uoregon.edu/research/tau/docs.php)



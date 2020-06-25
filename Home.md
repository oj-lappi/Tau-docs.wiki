This wiki documents how I installed Tau on CSC's puhti (puhti.csc.fi) for performance engineering purposes.

An introduction to TAU
----------------------

Start with **Installation**:

 - [Server](https://github.com/oj-lappi/Tau-docs/wiki/Install-serverside-tau)
 - [Desktop tools](https://github.com/oj-lappi/Tau-docs/wiki/Install-desktop-analysis-tools)

Collect some data with the default sampling method:

 - [Sampling an application](https://github.com/oj-lappi/Tau-docs/wiki/Collecting-Data-with-Tau-commander#sampling-a-profile)

Look at the data in paraprof:

 - [ParaProf](https://github.com/oj-lappi/Tau-docs/wiki/Analyzing-data#paraprof)


***


From here, you can move on to:

 - [Configuring taudb and perfexplorer](https://github.com/oj-lappi/Tau-docs/wiki/Install-desktop-analysis-tools#configuring-taudbperfdmf) and [loading data into taudb](https://github.com/oj-lappi/Tau-docs/wiki/Analyzing-data#loading-profiles-into-the-database) in order to explore the scalability of the data in [PerfExplorer](https://github.com/oj-lappi/Tau-docs/wiki/Analyzing-data#perfexplorer)
 - [Configuring tau commander](https://github.com/oj-lappi/Tau-docs/wiki/Configuring-TAU-Commander) to collect other data, or running a trace to explore in [Jumpshot](https://github.com/oj-lappi/Tau-docs/wiki/Analyzing-data#jumpshot)
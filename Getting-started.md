[[_TOC_]]

## The command line options

In order to use `BaHaMAS`, it is enough to run it with the appropriate command line option(s).
There are many and they are divided in two different categories.
The first command line option is indeed an execution mode and it will trigger a given behaviour of `BaHaMAS`.
If you are a bit familiar with `git`, you will already know this mechanism.
The execution modes do not start with dashes and running `BaHaMAS` without any option will print an overview of the available ones.
Each execution mode can be followed by command line options which start with a `dash`.
Each long option starts with `--`, while the short ones begin with `-`.
There is a short version for many of the options and this helps the user in running `BaHaMAS`.
In order to be even more user friendly, the short options can be combined, always using a single `-`.
For example `-pc` is equivalent to `-p -c`.
Some options require a value and this has to be specified right after the option, using a equal sign or a space or a combination of both as separation.
For instance, to pass the value `1000` to the option `-m`, possible alternatives are `-m=1000` or `-m 1000` or `-m = 1000`.

Usually, `BaHaMAS` is run specifying an execution mode followed, if needed, by additional options.
There are few exceptions to the previous statement: The `--setup`, `--version` and `--help` options shall be specified in first place and will make `BaHaMAS` ignore anything that follows.
Optionally, the name of the LQCD software can be given at the very beginning of the command line, immediately after `BaHaMAS`.
This allows to make `BaHaMAS` use a different software as that specified in the setup.

Manual pages have been written for all execution modes and using the `--help` option after any mode will open the corresponding manual page.
The user environment can also be modified during the setup to offer the possibility to run the `man` command to access the `BaHaMAS` documentation (e.g. `man BaHaMAS` or `man BaHaMAS-continue`).
Manual pages are also available as `.md` files [in the repository](https://gitlab.itp.uni-frankfurt.de/lattice-qcd/ag-philipsen/BaHaMAS/-/tree/develop/Manual_Pages) and can then also be read directly in the browser. To reduce the possibility of inconsistent information, we prefer not to report here a detailed description of available options and we refer to the manual pages for more information.


## Setting up BaHaMAS
<sup>To be updated</sup>

Using the `--setup` option it is possible to configure `BaHaMAS`, providing it with all the user information needed to work properly.
In the setup, you will be asked to fill out a form with a very rudimentary, but functional GUI.
`BaHaMAS` has plenty of functionality and, therefore, you will be asked to provide quite some information.
Nevertheless, if you plan to use only some features (e.g. you would like just to monitor your simulations), then you will not need to fill out the form completely.
Consider that you can *at any time* run again `BaHaMAS` with the `--setup` option, in order to modify or add some information.
Moreover, if you did not fill out a needed field, you will be notified when running the software.
This means that you can get interactively get feedback from BaHaMAS itself.

At the beginning of the setup, you are asked if you would like to activate coloured output.
Since some functionality is based on colours, we highly recommend to enable this feature.
At the moment, `BaHaMAS` is thought to be run in a terminal which support 256 colours.
Around in the web there are some discussions about how to understand [how many colours a terminal emulator supports](https://unix.stackexchange.com/questions/23763/checking-how-many-colors-my-terminal-emulator-supports/23789#23789).
Even though some people worked on [scripts to get the number of supported colours](https://github.com/l0b0/xterm-color-count), it does not seem to be easy to make a universal script.
We are aware that using the 256 colours scheme may be a limitation for some user, but on the other hand the [list of terminals supporting 256 colours](https://fedoraproject.org/wiki/Features/256_Color_Terminals#Documentation) seems to be long enough to justify our decision.
We do not exclude to provide a reduced coloured output support in the future.

As already mentioned, the main part of the setup consists in filling out a form.
Here in the following some additional information about the meaning of each field.

|       Name of the field          | Description |
|       :---------------:          | ----------- |
| `BHMAS_userEmail`                | Email for communications about jobs (e.g. failures). |
| `BHMAS_submitDiskGlobalPath`     | Disk from which the jobs are submitted. |
| `BHMAS_runDiskGlobalPath`        | Disk from which the jobs are run. |
| `BHMAS_GPUsPerNode`              | Number of GPUs per node. |
| `BHMAS_jobScriptFolderName`      | Name of the folder where the job scripts are collected. |
| `BHMAS_excludeNodesGlobalPath`   | Local or remote file with the directive to exclude nodes. |
| `BHMAS_projectSubpath`           | Path to the folder containing the first parameter folder. |
| `BHMAS_hmcGlobalPath`            | Production executable to be run in jobs. |
| `BHMAS_inputFilename`            | Name of the input file. |
| `BHMAS_jobScriptPrefix`          | Prefix of the job-script file name. |
| `BHMAS_outputFilename`           | Name of the output file (e.g. with measurements). |
| `BHMAS_acceptanceColumn`         | Number of the column containing the outcome (0 or 1) of the Metropolis step. Numbering starts from 1. |
| `BHMAS_useRationalApproxFiles`   | Whether to read the approximation coefficients from file. |
| `BHMAS_rationalApproxGlobalPath` | Folder containing the rational approximation files. |
| `BHMAS_approxHeatbathFilename`   | Rational approx. to draw the  pseudofermion fields. |
| `BHMAS_approxMDFilename`         | Rational approx. for the molecular dynamics. |
| `BHMAS_approxMetropolisFilename` | Rational approx. for the Metropolis test. |
| `BHMAS_databaseFilename`         | Name of the file containing the database. |
| `BHMAS_databaseGlobalPath`       | Folder where the the database files are stored. |
| `BHMAS_inverterGlobalPath`       | Executable to act on produced configuration. |
| `BHMAS_thermConfsGlobalPath`     | Folder where thermalised configurations are stored. |
| `BHMAS_maximumWalltime`          | Maximum scheduler wall time, `days-hours:min:sec`. |
| `BHMAS_walltime`                 | Default jobs wall time, `days-hours:min:sec`. |
| `BHMAS_clusterPartition`         | Default partition to be used. |
| `BHMAS_clusterNode`              | Default node or node list to be used.|
| `BHMAS_clusterConstraint`        | Default hardware constraint to be used.|
| `BHMAS_clusterGenericResource`   | Default cluster resource selection. |

Few remarks are probably helpful.
* The `submitDiskGlobalPath`, `runDiskGlobalPath` and `projectSubpath` variables above could be a bit confusing.
Basically, they are used to build the global path of the folders from which the jobs are submitted and run.
In particular:
  - global path from which jobs are submitted:<br>
    `submitDiskGlobalPath/projectSubpath/parametersPath`
  - global path from which jobs are run:<br>
    `runDiskGlobalPath/projectSubpath/parametersPath`


  where `parametersPath` is [the parameters folder structure](General-overview#the-physical-parameters-in-the-path) `NfX/muiX/massXXXX/ntX/nsXX`.

* Inserting the value of a field in the setup procedure, the content of a **previous** field can be used with the `${...}` syntax, where `...` has to be substituted with the label of the field.
For example, supposing we want to use the same disk to submit and run simulations, we can write `${BHMAS_submitDiskGlobalPath}` in the `BHMAS_runDiskGlobalPath` field, but **not the vice versa**!
* Unfortunately, the rudimentary GUI to set up `BaHaMAS` does not allow to do any sort of copy and paste.
This means that the user will have to type a bit more, paying attention when writing the names of the fields.
The reason behind not using a more advanced GUI is that often `BaHaMAS` is used on clusters and it is in general not guaranteed to have there very sophisticated programs and, actually, the more basic tools are used the better.
Already, to somehow face this problem, we implemented the `--setup` option using two different tools ([`dialog`](https://linux.die.net/man/1/dialog) and [`whiptail`](https://linux.die.net/man/1/whiptail)).
It could still happen that none of them is installed and you will be notified about that in case.
Then, either install one of them or follow the documentation for developer in order to [manually set up `BaHaMAS`](Technicalities) (a very very basic bash knowledge is needed to complete this manual procedure, it should not be a big deal).
* Some of the fields in the setup refer to default values which will be used if the correspondent command line option is not specified to overwrite them.
For example, setting `BHMAS_walltime` to `7-00:00:00` will attribute 7 days as default duration of every submitted job.
Using later the `--walltime` option of `BaHaMAS` allows to change such a duration.

<a href="#top">Go to top :arrow_up:</a>


## The betas file
<sup>To be updated</sup>

The betas file shall be used to specify the values of beta at which the simulations have to be run.
However, it is not just about a list of numbers stored somewhere.
The betas file can be thought as a local configuration file for a set of simulations and it has to be filled out following few simple rules.
* Each line corresponds to a different simulation.
* The value of beta **must** appear in **first position**.
* All the other fields may be specified in any order using a given prefix.
* Whole lines or part of them can be commented-out using the `#` symbol.

Using it in a smart way allows to handle simulations in a very convenient and comfortable way.
`BaHaMAS` is quite strict parsing the betas file and each field has to respect a precise format, which is worth summarising here in the following, together with a short description.

| Prefix | Extended Reg. Expr. | Description |
| :----: | :-----------------: | ----------- |
|        | `[0-9][.][0-9]{4}`  | The beta value has to be given in first position without any prefix. Exactly **4** decimal digits must be specified. |
|  `s`   | `[0-9]{4}` | The **4** digits seed is needed for the pseudo random number generator in the simulation as well as for some folder and file nomenclature. It is then **mandatory**, unless the (deprecated) option `--doNotUseMultipleChains` is given. |
|  `i`   | `[0-9]+(-[0-9]+)*` | Using this field, it is possible to specify the number of integration steps that have to be done on each timescale in the Molecular Dynamics part of the simulation. Specify the number of steps separated by a `-` **without spaces**. In this way also the number of time scales to be used will be specified. This field is **mandatory**. |
|  `r`   | `([0-9]+\|last)` | **Optionally**, a resume directive can be given, which will be used only in combination with a continue option (e.g. `-c` or `-C`). There are two possibilities. Using the string `rlast`, the simulation will be resumed from the last available long-term check-point. Specifying instead an integer number after the prefix `r`, the simulation will be brought back in history and it will be resumed from an older long-term checkpoint. More information can be found in the description of the `--continue` option. |
|  `g`   | `[1-9][0-9]*` | The `g` prefix stands for *goal*. It refers to the statistics that should be accumulated for a simulation. `BaHaMAS` uses this information to determine the number of trajectories to be put in the input file of the simulation. In turn, to do so, the number of the last produced trajectory is read out of the output file and this requires some care from the user. In fact, if an output file is not present (e.g. when starting a simulation), the number specified after the `g` prefix stands for the number of trajectories that have to be produced. If, instead, a simulation is resumed or continued, the goal number refers to the number of the last trajectory that has to be produced. This subtle difference plays a role because a simulation does not always start from trajectory number 0. [Few examples](Getting-Started#resuming-a-simulation) will clarify the point further. Clearly, it is an **optional** field. |
|  `t`   | `[0-9]+([.][0-9]*)?` | This entry may be **optionally** used to specify an average time needed by the production software to finish one trajectory. If provided, `BaHaMAS` will automatically calculate the wall time to be put in the job-script file. Note that you do not need to put this entry on each line. If provided at least for one line in the betas file, `BaHaMAS` will assume, as time per trajectory for the betas without the `t` field, the specified time for the closest beta. If different times for different seeds are provided for the closest beta, the highest is used. **Attention:** Specifying a wall time in [the setup procedure](Getting-Started#setting-up-bahamas) or providing a wall time from command line option will make `BaHaMAS` ignore any `t` field provided in the betas file. |


Many restriction imposed in the regular expressions above are due to the origin of `BaHaMAS` and they could change in future.

A typical betas file could look like the following
```bash
  5.4280   s4280   i10-23   g95000   t170   rlast
  5.4280   s3546   i10-23   g95000          rlast
  5.4280   s6558   i10-23   g95000          rlast
  5.4280   s0405   i10-23   g95000          rlast

  5.4310   s4310   i10-23   g85000          rlast
  5.4310   s9410   i10-23   g85000          rlast
  5.4310   s5407   i10-23   g85000          rlast
  5.4310   s7846   i10-23   g85000          rlast

# 5.4340   s4340   i10-21   g75000   t165   rlast
# 5.4340   s3515   i10-21   g75000          rlast
# 5.4340   s1353   i10-21   g75000          rlast
# 5.4340   s0604   i10-21   g75000          rlast
```
where all the fields have been specified but beta `5.434` has been out commented and it will be ignored by `BaHaMAS`.

#### Resuming a simulation
<sup>To be updated</sup>

Due to several possibilities implemented in `BaHaMAS` about how to specify the measurements to be done while resuming a simulation, the user could be a bit confused about how these alternatives interact and which one has the priority. 
The logic followed when using `BaHaMAS` to continue a simulation (e.g. with the `-c` or `-C` option) is quite simple.
* If the `--measurements` option is given, then it will be used. Otherwise,
* if the `--continue = [number]` option is given, then it will be used. Otherwise,
* if the `g[number]` field is present in the betas file, then it will be used. Otherwise,
* the measurement option in the input file is not modified.


From the description provided above about the `g` field in the betas file, it could be not perfectly clear the difference between using this field starting a simulation or continuing it.
Few examples should help sorting out any question.
*  Suppose to have done 1000 Monte Carlo steps of thermalisation from hot and 4000 from conf.
Starting a new chain with `g50000` and supposing it ends without problems will produce a chain with 50000 trajectories, whose last has the number 54999 (counting from 0). 
If we now want 30000 trajectories more, so 80000 in total, we must write `g85000` in the betas file, since `BaHaMAS` will find an output file and it will read the last trajectory number from it. 
Giving `g80000` would result in continuing the simulation up to the 80000<sup>th</sup> trajectory, namely in having accumulated only 75000 measurements.
* Suppose to have done 1000 Monte Carlo steps from hot and that you would like to do 4000 from conf.
You will need to use `g4000` in the betas file.
If, let us say, your thermalisation from conf crashes and you wish to resume it at trajectory 3000, then you will need to use `g5000` in the betas file.
Using again `g4000` would make the simulation stop at the 4000<sup>th</sup> trajectory, having then only 3000 trajectories in the thermalisation from conf.
* Suppose to have to do the thermalisation from hot and that you wish to do 1000 Monte Carlo steps.
`g1000` will be the correct field to be used in the betas file, even if the simulation crashes and it needs to be resumed.
The reason behind this special case is that the number of trajectories produced coincides with the number of the last trajectory (plus one, if the first trajectory is the number 0).

<a href="#top">Go to top :arrow_up:</a>


## Getting the simulation status
<sup>To be updated</sup>

From where the beta folders are located, the `--liststatus` option of `BaHaMAS` can be used to obtain an overview of the simulations in that folder.
At the moment, the betas file is completely ignored and all the betas folder are considered.
Using the secondary option **`--showOnlyQueued`**, only the information about submitted simulations will be displayed.
The content of each column should be self-explanatory, but since almost each column can be coloured in different ways in order to give a specific information, it is worth going through each of them, explaining the colour scheme we used.

1. The **`Beta`** column  
A short version of the beta folder name is here printed as `X.XXXX_sYYYY_ZZ` where the suffix `_ZZ` is `_fH` for thermalisations from hot, `_fC` for thermalisations from conf and `_NC` for new chains.
A red entry in the `Beta` column signals that for such a simulation some observables have changed despite that, in the Metropolis test, the new configuration has been rejected and the stored configuration is identical to the previous one.
Usually this is connected to a hardware (e.g. I/O) problem.

1. The **`Traj. Done`** column  
A red entry indicates that the observables file has to be cleaned, because it contains repeated trajectories.
This number coincides with the number of lines of the output files if this has not to be cleaned, otherwise it contains the difference between the trajectory number on the last and on the first line.

1. The **`Acceptance`** columns  
The two acceptance rate columns may contain red, dark orange, green, yellow or orange entries, depending on the value.
If the acceptance is too low and then red or dark orange, the simulations should be stopped and continued doing more integration steps in the molecular dynamics part.
Yellow and orange acceptance rates are higher than optimal (green) values.

1. The **`integration steps`** column  
Here no special colour code is used and the number of integration steps used in the molecular dynamics part of the simulations are reported.

1. The **`Status`** column  
It can contain either `notQueued` or `PENDING` (in yellow) or `RUNNING` (in green).

1. The **`MaxSpikeDS/s`** column   
A red entry signals that suspiciously large differences of Hamiltonians in the Metropolis test have been detected and it could mean that an I/O error occurred or that something broke.
The number reported in this column is how far from the mean value is the furthest `DS` in the history (in standard deviations unit).
For example, **2.35** would mean that a spike at **2.35 &sigma;** from the mean value occurred.
This check is not done for thermalisations, where big differences can appear.

1. The **`Plaq: <Last1000>  Pmax-Pmin  MaxSpikeDP/s`** column   
These three columns carry information about the plaquette values.
In the first the average of the last 1000 values is reported, `Pmax-Pmin` refers to the (smallest) interval in which all values of the plaquette occur (in the whole history), while `MaxSpikeDP/s` is the analogue of `MaxSpikeDS/s` column but using the plaquette as quantity istead of `DS`.
A red entry in this last column, which appears in case of suspiciously large values, might signal I/O errors or that something broke.

1. The **`Last tr. finished`** column  
Using the date and time of the last modification of the output file, the seconds elapsed since the last measurements are here printed.
A red entry signals that such a number has become too large and the corresponding simulation is either finished or probably stuck.

1. The **`Tr. number`** column  
Here the number of the last trajectory is printed.
It is in general different from the number of trajectories done, because of a possible previous thermalisation or simply because the first trajectory is the number `0`.

1. The **`time per trajectory`** column  
This column will contain the times in seconds needed to complete the last trajectory and to complete one (on average).
Using the secondary option **`--doNotMeasureTime`**, this column will show many `notMeasured` strings.


If some information cannot be obtained because of any reason, `BaHaMAS` goes on, simply printing a series of minus `----` in the correspondent field.
This implies to always obtain the same layout.

<a href="#top">Go to top :arrow_up:</a>


## Getting the project overview
<sup>To be updated</sup>

The `--database` option of `BaHaMAS` was developed to keep under control **all** the simulations run in a project and it is incredibly useful to routinely check the produced data.
It has to be thought as a kind of different mode in which `BaHaMAS` can be run or even as a different (sub)program and, because of that, the database functionality has a separate helper and separate options.
Entering the database mode via the `--database` option, it is possible to
* display part of the database customising the layout or
* update the database (also periodically) or
* produce a report of the full project and/or show a subset of simulations.

The first two possibilities above come with some optional additional options and it is better to discuss each feature in more detail.

#### Displaying and filtering the database
<sup>To be updated</sup>

This is the default behaviour of the database, which means that, if `BaHaMAS` is run only with the `--database` option, then the full database is displayed.
Here, the user has the freedom to customise the layout of the table which is printed to the standard output.
To specify which column should be displayed (and in which order), the **`--columns`** option has to be used, followed by one or more strings corresponding to the header of the columns.
The **available fields** are specified in the database helper and the short explaination there provided should not need further explainations.
For example, to display the mass, the spatial temporal extent, the beta value, the accumulated statistics and the status of the simulation exactly in this order, the option  
`--columns ${massPrefix} ns beta_chain_type trajNo status` has to be provided, where `${massPrefix}` has to be substituted with the mass prefix (usually `mass` in staggered simulations and `k` in Wilson ones).
Providing the **`--sum`** option, the total number of trajectories of each parameter set will be calculated and displayed.  
If running the database from where also the `--liststatus` option of `BaHaMAS` is run, i.e. from where the betas folder are placed, just because interested in displaying only the simulations there present, then it would be needed to specify one filtering option for each parameter contained in the path.
This can become quite annoying and it can be easily done by `BaHaMAS` alone.
Just use the **`--local`** option in order to filter the database using the parameters contained in the path.
At the moment, this option requires *all* parameters to be extracted from the path.
Said differently, it has to be used from the innermost directory (i.e. from where the betas folder are present).  
The last updated database per day is stored in the `BHMAS_databaseGlobalPath` folder specifying in the [`BaHaMAS` setup](Getting-started#setting-up-bahamas).
It could be necessary, to display not the most recently produced database, but a previous one.
To do so, use the **`--file`** option followed by the name of the file containing the database you wish to display.

#### Updating the database
<sup>To be updated</sup>

To update the database, it is sufficient to use the **`--update`** option.
By default, `BaHaMAS` will look for all existing directories containing data and it will update the database.
For large projects, and also depending on the cluster filesystem, this operation may take a while.
Moreover, if, for example, some simulations are finished and they will not be continued, it could be desirable to exclude them to the database.
It is then possible to tell `BaHaMAS` to consider only some folders when updating the database.
In order to do so, you should create a file containing the **global path** to the directories where the beta folders you wish to have in the database are placed.
A typical line will read something like `/pathToSubmitDisk/nameOfTheProject/NfX/muiX/massXXXX/ntX/nsXX` and lines starting with `#` will be ignored.
Once ready, such a file can be given to `BaHaMAS` as value of the **`--file`** option, of course, together with `--update`.  
One of the main advantage of having the `--database` option is that to display the information about a bunch of simulations is immediate and, then, almost always much faster than using the `--liststatus` option.
On the other hand, though, the simulation status printed using the database will be referring to some point in time in the past, precisely to when the database was updated.
It is then important to regularly update it and this is possible with two slightly different approaches.
* Specifying a **sleep time** after the `--update` option, the database will be repeatedly updated .
Such a sleep time is a string *without spaces* with numbers followed by d (days), h (hours), m (minuites) and s (seconds).
Specifying `2h30m`, the database will be updated every two hours and half.
* Specifying an **update time** after the `--update` option, the database will be updated once per day, always at the same time.
Such an update time has to be provided in the format `hh:mm:ss` with 24h format for hours (seconds or minutes and seconds can be omitted).

If you decide to use one of these two features, it can be useful to run `BaHaMAS` in background in, for example, a screen session, to avoid it to be killed when closing the ssh connection to the cluster.

#### Report and show from the database
<sup>To be updated</sup>

One of the most useful features of `BaHaMAS` is, without any doubt, the **`--report`** option of the database mode.
Using it, a report with plenty of information about *all* the simulations contained in the databased is produced.
In it simulations are counted according to some criterions like
* running on probably problematic hardware (e.g. I/O errors occurred),
* having too low, low, optimal, high or too high acceptance rate,
* being pending or running,
* being stuck or finished,
* just running fine,
* having the output files to be cleaned.

Next to each group, you will find the number of simulations with such a characteristic.
The colour of such a number helps interpreting the report.
Any red entry signals that there is something to pay attention to and, probably, to be fixed.
At the end of the report, the user is encouraged to the **`--show`** option of the database mode to display a set of simulations.
This line is printed either in green, if the database did not encounter any problem, or in red, if something to be investigated was found.

The **`--show`** option allows to display groups of simulations exactly as classified in the report.
It interactively asks the user which group shall be displayed and the user has to pick up one from a list of alternatives.

The typical pattern to regularly check the simulations of an ongoing project is to keep the database reasonably updated and, then, to look at the report from time to time (e.g. once a day).
In case of red light, the show feature is used to quickly find the problematic runs and the user can handle *hundrends* of simulations with not so much work!

<a href="#top">Go to top :arrow_up:</a>

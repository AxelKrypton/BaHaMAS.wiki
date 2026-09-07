- [The command line options](#the-command-line-options)
- [Setting up BaHaMAS](#setting-up-bahamas)
- [The betas file](#the-betas-file)
    - [Resuming a simulation](#resuming-a-simulation)
- [Getting the simulation status](#getting-the-simulation-status)
- [Getting the project overview](#getting-the-project-overview)
    - [Displaying and filtering the database](#displaying-and-filtering-the-database)
    - [Updating the database](#updating-the-database)
    - [Report and show from the database](#report-and-show-from-the-database)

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
Manual pages are also available as `.md` files [in the repository](https://github.com/AxelKrypton/BaHaMAS/tree/develop/Manual_Pages) and can then also be read directly in the browser. To reduce the possibility of inconsistent information, we prefer not to report here a detailed description of available options and we refer to the manual pages for more information.


## Setting up BaHaMAS

Using the `--setup` option it is possible to configure `BaHaMAS`, providing it with all the user information needed to work properly.
In the setup, you will be asked to fill out a form with a very rudimentary, but functional GUI.
`BaHaMAS` has plenty of functionality and, therefore, you will be asked to provide quite some information.
Nevertheless, if you plan to use only some features (e.g. you would like just to monitor your simulations), then you will not need to fill out the form completely.
Consider that you can *at any time* run again `BaHaMAS` with the `--setup` option, in order to modify or add some information.
Moreover, if you did not fill out a needed field, you will be notified when running the software.
This means that you can interactively get feedback from BaHaMAS itself.

At the beginning of the setup, you are asked if you would like to activate coloured output.
Since some functionality is based on colours, we highly recommend to enable this feature.
At the moment, `BaHaMAS` is thought to be run in a terminal which support 256 colours.
Around in the web there are some discussions about how to understand [how many colours a terminal emulator supports](https://unix.stackexchange.com/questions/23763/checking-how-many-colors-my-terminal-emulator-supports/23789#23789).
Even though some people worked on [scripts to get the number of supported colours](https://github.com/l0b0/xterm-color-count), it does not seem to be easy to make a universal script.
We are aware that using the 256 colours scheme may be a limitation for some user, but on the other hand the [list of terminals supporting 256 colours](https://fedoraproject.org/wiki/Features/256_Color_Terminals#Documentation) seems to be long enough to justify our decision.
We do not exclude to provide a reduced coloured output support in the future.

As already mentioned, the main part of the setup consists in filling out a form.
Here in the following table you can find an example of a possible value of each field and you can hover on the field label to let a description appear.

<div align="center">

| Name of the field (hover for description) | Example |
| :---------------: | :-----: |
| <span title="The name of the software to be used">                                              `BHMAS_lqcdSoftware`                    </span> | `CL2QCD`                                        |
| <span title="Email for communications about jobs (e.g. failures)">                              `BHMAS_userEmail`                       </span> | `john@doe.com`                                  |
| <span title="Disk from which the jobs are submitted">                                           `BHMAS_submitDiskGlobalPath`            </span> | `/project/disk/user`                            |
| <span title="Disk from which the jobs are run">                                                 `BHMAS_runDiskGlobalPath`               </span> | `/scratch/disk/user`                            |
| <span title="Number of GPUs per node">                                                          `BHMAS_GPUsPerNode`                     </span> | `4`                                             |
| <span title="Name of the folder where the job scripts are collected">                           `BHMAS_jobScriptFolderName`             </span> | `JobScripts`                                    |
| <span title="Local or remote file with the directive to exclude nodes">                         `BHMAS_excludeNodesGlobalPath`          </span> | `remote:/home/user/excluded_nodes.txt`          |
| <span title="Path to the folder containing the first parameter folder">                         `BHMAS_projectSubpath`                  </span> | `WilsonProject`                                 |
| <span title="Compiled production executable (e.g. for CL2QCD) to be run in jobs">               `BHMAS_productionExecutableGlobalPath`  </span> | `/project/disk/user/cl2qcd/build/hmc_v1.0`      |
| <span title="Path to the codebase to be compiled (e.g. for openQCD-FASTSUM)">                   `BHMAS_productionCodebaseGlobalPath`    </span> | `/project/disk/user/openQCD-FASTSUM`            |
| <span title="Target in the 'Makefile' to be used to compile codebase">                          `BHMAS_productionMakefileTarget`        </span> | `qcd1`                                          |
| <span title="Compiler to be used to compile the codebase">                                      `BHMAS_compiler`                        </span> | `$(which mpicc)`                                |
| <span title="Compiler options to be used">                                                      `BHMAS_compilerFlags`                   </span> | `-std=c99 -O2 -DAVX -DFMA3 -Werror -Wall`       |
| <span title="Path to the folder containing the MPI header file">                                `BHMAS_folderWithMPIHeaderGlobalPath`   </span> | `${BHMAS_compiler/%bin\/mpicc/include}`         |
| <span title="Name of the input file">                                                           `BHMAS_inputFilename`                   </span> | `qcd.input`                                     |
| <span title="Name of the output file (e.g. with measurements)">                                 `BHMAS_outputFilename`                  </span> | `rhmc_output`                                   |
| <span title="Whether to read the approximation coefficients from file">                         `BHMAS_useRationalApproxFiles`          </span> | `TRUE`                                          |
| <span title="Folder containing the rational approximation files">                               `BHMAS_rationalApproxGlobalPath`        </span> | `${BHMAS_submitDiskGlobalPath}/RationalApprox/` |
| <span title="Rational approx. to draw the  pseudofermion fields">                               `BHMAS_approxHeatbathFilenameSuffix`    </span> | `Approx_Heatbath`                               |
| <span title="Rational approx. for the molecular dynamics">                                      `BHMAS_approxMDFilenameSuffix`          </span> | `Approx_MD`                                     |
| <span title="Rational approx. for the Metropolis test">                                         `BHMAS_approxMetropolisFilenameSuffix`  </span> | `Approx_Metropolis`                             |
| <span title="Name of the file containing the database">                                         `BHMAS_databaseFilename`                </span> | `OverviewDatabase`                              |
| <span title="Folder where the the database files are stored">                                   `BHMAS_databaseGlobalPath`              </span> | `${BHMAS_submitDiskGlobalPath}/SimDatabase`     |
| <span title="Executable to act on produced configuration">                                      `BHMAS_measurementExecutableGlobalPath` </span> | `/project/disk/user/cl2qcd/build/inverter_v1.0` |
| <span title="Folder where thermalised configurations are stored">                               `BHMAS_thermConfsGlobalPath`            </span> | `${BHMAS_runDiskGlobalPath}/ThermalizedConfs`   |
| <span title="Maximum scheduler wall time, 'days-hours:min:sec'">                                `BHMAS_maximumWalltime`                 </span> | `21-00:00:00`                                   |
| <span title="Number of cores per node to be used in a CPU job">                                 `BHMAS_coresPerNode`                    </span> | `40`                                            |
| <span title="Whether to measure the chiral condensate (if deactivatable in the LQCD software)"> `BHMAS_measurePbp`                      </span> | `FALSE`                                         |
| <span title="Prefix of the job-script file name">                                               `BHMAS_jobScriptPrefix`                 </span> | `job.hmc.openQCD`                               |
| <span title="Command to be used to run the executable in the job script file">                  `BHMAS_jobRunCommand`                   </span> | `srun`                                          |
| <span title="Wall time to be used for simulations, 'days-hours:min:sec'">                       `BHMAS_walltime`                        </span> | `1-00:00:00`                                    |
| <span title="Container command used to run the executables">                                    `BHMAS_jobContainerCommand`             </span> | `singularity exec /path/to/container.sif`       |
| <span title="Default partition to be used">                                                     `BHMAS_clusterPartition`                </span> | `gpu_partition`                                 |
| <span title="Default node or node list to be used">                                             `BHMAS_clusterNode`                     </span> | `jwc00n[001-300]`                               |
| <span title="Default hardware constraint to be used">                                           `BHMAS_clusterConstraint`               </span> | `hawaii`                                        |
| <span title="Default cluster resource selection">                                               `BHMAS_clusterGenericResource`          </span> | `gpu:4`                                         |

</div>

Few remarks are probably helpful.

* The `BHMAS_submitDiskGlobalPath`, `BHMAS_runDiskGlobalPath` and `BHMAS_projectSubpath` variables above could be a bit confusing.
  Basically, they are used to build the global path of the folders from which the jobs are submitted and run.
  In particular:

    - global path from which jobs are submitted:<br>
      `${BHMAS_submitDiskGlobalPath}/${BHMAS_projectSubpath$}/${parametersPath}`

    - global path from which jobs are run:<br>
      `${BHMAS_runDiskGlobalPath}/${BHMAS_projectSubpath}/${parametersPath}`

  where `parametersPath` is [[the parameters folder structure|General-overview#the-physical-parameters-in-the-path]], i.e. `NfX/muiX/massXXXX/ntX/nsXX`.

* Inserting the value of a field in the setup procedure, the content of a **previous** field can be used with the `${...}` syntax, where `...` has to be substituted with the label of the field.
  For example, supposing we want to use the same disk to submit and run simulations, we can write `${BHMAS_submitDiskGlobalPath}` in the `BHMAS_runDiskGlobalPath` field, but **not the vice-versa**!

* It might be that the rudimentary GUI to set up `BaHaMAS` does not allow to do any sort of copy and paste (this depends on the machine).
  This means that the user will have to type a bit more, paying attention when writing the names of the fields.
  The reason behind not using a more advanced GUI is that often `BaHaMAS` is used on clusters and it is in general not guaranteed to have there very sophisticated programs and, actually, the more basic tools are used the better.
  Already, to somehow face this problem, we implemented the `--setup` option using two different tools ([`dialog`](https://linux.die.net/man/1/dialog) and [`whiptail`](https://linux.die.net/man/1/whiptail)).
  It could still happen that none of them is installed and you will be notified about that in case.
  Then, either install one of them or follow the documentation for developer in order to [[manually set up `BaHaMAS`|Technicalities]] (a very very basic bash knowledge is needed to complete this manual procedure, it should not be a big deal).

* Some of the fields in the setup refer to default values which will be used if the correspondent command line option is not specified to overwrite them.
  For example, setting `BHMAS_walltime` to `7-00:00:00` will attribute 7 days as default duration of every submitted job.
  Using later either the `--walltime` option of `BaHaMAS` or the `t` field in the betas file allows to change such a duration.

<a href="#top">Go to top :arrow_up:</a>


## The betas file

The betas file shall be used to specify the values of beta at which the simulations have to be run.
However, it is not just about a list of numbers stored somewhere.
The betas file can be thought as a local configuration file for a set of simulations and it has to be filled out following few simple rules.

* Each line corresponds to a different simulation.
* The value of beta **must** appear in **first position**.
* All the other fields may be specified in any order using a given prefix.
* Whole lines or part of them can be commented-out using the `#` symbol.

Using it in a smart way allows to handle simulations in a very convenient and comfortable way.
`BaHaMAS` is quite strict parsing the betas file and each field has to respect a precise format, which is worth summarising here in the following, together with a short description.

| Prefix | [Extended Regex](https://en.wikipedia.org/wiki/Regular_expression#Syntax) | Description |
| :----: | :-----------------: | ----------- |
|        | `[0-9][.][0-9]{4}`  | The beta value has to be given in first position without any prefix. One digit before comma and exactly **4** decimal digits must be specified. |
|  `s`   | `[0-9]{4}` | The **4** digits seed is needed for the pseudo random number generator in the simulation as well as for some folder and file nomenclature. It is then **mandatory**, unless the (deprecated) option `--doNotUseMultipleChains` is given. |
|  `i`   | `[0-9]+(-[0-9]+)*` | Using this field, it is possible to specify the number of integration steps that have to be done on each timescale in the Molecular Dynamics part of the simulation. Specify the number of steps separated by a `-` **without spaces**. In this way also the number of time scales to be used will be specified. This field is **mandatory**. |
|  `r`   | `([0-9]+\|last)` | **Optionally**, a resume directive can be given, which will be used only in `continue` or `continue-thermalization` modes. There are two possibilities. Using the string `rlast`, the simulation will be resumed from the last available long-term check-point. Specifying instead an integer number after the prefix `r`, the simulation will be brought back in history and it will be resumed from an older long-term checkpoint. More information can be found in the description of the `continue*` modes manual pages. |
|  `g`   | `[1-9][0-9]*` | The `g` prefix stands for *goal*. It refers to the statistics that should be accumulated for a simulation. `BaHaMAS` internally uses this information to determine the number of trajectories to be put in the input file of the simulation. Clearly, it is an **optional** field. |
|  `t`   | `[0-9]+([.][0-9]*)?` | This entry may be **optionally** used to specify an average time needed by the production software to finish one trajectory. If provided, `BaHaMAS` will automatically calculate the wall time to be put in the job-script file. Note that you do not need to put this entry on each line. If provided at least for one line in the betas file, `BaHaMAS` will assume, as time per trajectory for the betas without the `t` field, the specified time for the closest (uncommented) beta. If different times for different seeds are provided for the closest beta, the highest is used. **Attention:** Specifying a value for `BHMAS_walltime` in [[the setup procedure\|Getting-started#setting-up-bahamas]] or providing a wall time on the command line will make `BaHaMAS` ignore any `t` field provided in the betas file. |
|  `mp`  | `[0-9]\+,[0-9]\+` | This field can be specified **with CL2QCD and Wilson fermions only**. It enables _mass preconditioning_ using the number before the comma as integration steps on the third molecular dynamics timescale and the number after the comma as the decimal part of the preconditioning kappa. An example might be `22,1650` which wouldcorrespond to a preconditioning kappa of 0.165 and 22 integration steps. |
|  `pf`  | `[1-9][0-9]*` | This field can be specified **with CL2QCD and staggered fermions only**. It allows to specify a potentially different number of pseudofermions per chain and to keep track of psudofermions usage in the betas file. How this interacts with the `--pf` command line option is explained in the manual page of each execution mode. |

Many restriction imposed in the regular expressions above are due to the origin of `BaHaMAS` and they could be relieved in future.

A typical betas file could look like the following

```bash
  5.4280   s4280   i10-23   g100000   t170   rlast
  5.4280   s3546   i10-23   g100000          rlast
  5.4280   s6558   i10-23   g100000          rlast
  5.4280   s0405   i10-23   g100000          rlast

  5.4310   s4310   i54      g100000          rlast
  5.4310   s9410   i54      g100000          rlast
  5.4310   s5407   i54      g100000          rlast
  5.4310   s7846   i54      g100000          rlast

# 5.4340   s4340   i10-21   g50000   t165   rlast
# 5.4340   s3515   i10-21   g50000          rlast
# 5.4340   s1353   i10-21   g50000          rlast
# 5.4340   s0604   i10-21   g50000          rlast
```
where all the fields have been specified but beta `5.434` has been out commented and it will be ignored by `BaHaMAS`.

#### Resuming a simulation

Due to several possibilities implemented in `BaHaMAS` about how to specify the measurements to be done while resuming a simulation, the user could be a bit confused about how these alternatives interact and which one has the priority.
A detailed description can be found in the [manual pages](https://github.com/AxelKrypton/BaHaMAS/tree/develop/Manual_Pages) of the `continue` and `continue-thermalization` modes.

<a href="#top">Go to top :arrow_up:</a>


## Getting the simulation status

From where the beta folders are located, the `simulation-status` execution mode of `BaHaMAS` can be used to obtain an overview of the simulations in that folder.
At the moment, the betas file is completely ignored and all the betas folder are considered.
Using the secondary option **`--showOnlyQueued`**, only the information about submitted simulations will be displayed.

**Attention:** In the `simulation-status` execution mode, `BaHaMAS` will create in each betas folder a `${BHMAS_outputFilename}.BaHaMAS` file, which is optained from the output file of the LQCD production software.
This file has a fixed format, which does not depend on the used LQCD production software.
In this way, for example, the user could use such a format as input for a later analysis program, being then able to unify the analysis of data coming from different LQCD production software.

The content of each column in the report of the `simulation-status` execution mode should be self-explanatory, but since almost each column can be coloured in different ways in order to give a specific information, it is worth going through each of them, explaining the colour scheme used.

1. The **`Run ID`** column  
A short version of the beta folder name is here printed as `X.XXXX_sYYYY_ZZ` where the suffix `_ZZ` is `_fH` for thermalisations from hot, `_fC` for thermalisations from conf and `_NC` for new chains.
A red entry in the `Beta` column signals that for such a simulation one or more observables have changed despite that, in the Metropolis test, the new configuration has been rejected and the stored configuration is identical to the previous one.
Usually this is connected to a hardware (e.g. I/O) problem.

1. The **`Statistics`** column  
A red entry indicates that the observables file has to be cleaned, because it contains repeated trajectories.
This number coincides with the number of lines of the output files if this has not to be cleaned, otherwise it contains the difference between the trajectory number on the last and on the first line.

1. The **`Acceptance`** columns  
The two acceptance rate columns may contain red, dark orange, green, yellow or orange entries, depending on the value.
If the acceptance is too low and then red or dark orange, the simulations should be stopped and continued doing more integration steps in the molecular dynamics part.
Yellow and orange acceptance rates are higher than optimal (green) values.

1. The **`MD steps`** column  
Here no special colour code is used and the number of integration steps used in the molecular dynamics part of the simulations are reported.

1. The **`Status`** column  
It can contain either `notQueued` or `PENDING` (in yellow) or `RUNNING` (in green).

1. The **`MaxSpikeDH/s`** column  
A red entry signals that suspiciously large differences of Hamiltonians in the Metropolis test have been detected and it could mean that an I/O error occurred or that something broke.
The number reported in this column is how far from the mean value is the furthest `DS` in the history (in standard deviations unit).
For example, **2.35** would mean that a spike at **2.35 &sigma;** from the mean value occurred.
This check is not done for thermalisations, where big differences can appear.

1. The **`Plaquette <Last1000>  Pmax-Pmin  MaxSpikeDP/s`** columns  
These three columns carry information about the plaquette values.
In the first the average of the last 1000 values is reported, `Pmax-Pmin` refers to the (smallest) interval in which all values of the plaquette occur (in the whole history), while `MaxSpikeDP/s` is the analogue of `MaxSpikeDH/s` column but using the plaquette as quantity istead of `DH`.
A red entry in this last column, which appears in case of suspiciously large values, might signal I/O errors or that something broke.

1. The **`Last trajectory information`** columns  
In the first column the number of the last trajectory is printed.
It is in general different from the number of trajectories done, because of a possible previous thermalisation or simply because the first trajectory is the number `0`.  
Using the date and time of the last modification of the output file, the seconds elapsed since the last measurements are printed in the second column.
A red entry for running simulations signals that such a number has become too large and the corresponding simulation is either finished or probably stuck.

1. The **`Time/trajectory`** columns  
These columns will contain the times in seconds needed to complete the last trajectory and to complete one on average.
Using the secondary option **`--doNotMeasureTime`**, these columns will be replaced by a `notMeasured` string.


If some information cannot be obtained because of any reason, `BaHaMAS` goes on, simply printing a series of dashes `----` in the correspondent field.
This is useful to always obtain the same layout.

<a href="#top">Go to top :arrow_up:</a>


## Getting the project overview
<sup>To be updated</sup>

The `database` execution mode of `BaHaMAS` was developed to keep under control **all** the simulations run in a project and it is incredibly useful to routinely check the produced data.
It is probably the richest `BaHaMAS` execution mode in terms of functionality and own customisation command line options.
In the `database` execution mode, it is possible to

* display part of the database customising the layout or
* update the database (also periodically) or
* produce a report of the full project and/or show a subset of simulations.

The first two possibilities above come with some optional additional options and it is better to discuss each feature in more detail.

#### Displaying and filtering the database

This is the default behaviour of the database, which means that, if `BaHaMAS` is run only in the `database` execution mode without additional options, then the full database is displayed.
Here, the user has the freedom to customise the layout of the table which is printed to the standard output.
To specify which column should be displayed (and in which order), the **`--columns`** option has to be used, followed by one or more strings corresponding to the header of the columns.
The **available fields** are specified in the database helper and the short explaination there provided should not need further explainations.
For example, to display the mass, the spatial temporal extent, the beta value, the accumulated statistics and the status of the simulation exactly in this order, the option  
`--columns ${massPrefix} ns beta_chain_type trajNo status` has to be provided, where `${massPrefix}` has to be substituted with the mass prefix (usually `mass` in staggered simulations and `k` in Wilson ones).
Providing the **`--sum`** option, the total number of trajectories of each parameter set will be calculated and displayed.  
If running the database from where also the `simulation-status` execution mode of `BaHaMAS` is run, i.e. from where the betas folder are placed, just because interested in displaying only the simulations there present, then it would be needed to specify one filtering option for each parameter contained in the path.
This can become quite annoying and it can be easily done by `BaHaMAS` alone.
Just use the **`--local`** option in order to filter the database using the parameters contained in the path.
At the moment, this option requires *all* parameters to be extracted from the path.
Said differently, it has to be used from the innermost directory (i.e. from where the betas folder are present).  
The last updated database per day is stored in the `BHMAS_databaseGlobalPath` folder specifying in the [[`BaHaMAS` setup|Getting-started#setting-up-bahamas]].
It could be necessary, to display not the most recently produced database, but a previous one.
To do so, use the **`--file`** option followed by the name of the file containing the database you wish to display.

#### Updating the database

To update the database, it is sufficient to use the **`--update`** option.
By default, `BaHaMAS` will look for all existing directories containing data and it will update the database.
For large projects, and also depending on the cluster filesystem, this operation may take a while.
Moreover, if, for example, some simulations are finished and they will not be continued, it could be desirable to exclude them from the database.
It is then possible to tell `BaHaMAS` to consider only some folders when updating the database.
In order to do so, you should create a file containing the **global path** to the directories where the beta folders you wish to have in the database are placed.
A typical line will read something like `/pathToSubmitDisk/nameOfTheProject/NfX/muiX/massXXXX/ntX/nsXX` and lines starting with `#` will be ignored.
Once ready, such a file can be given to `BaHaMAS database` as value of the **`--file`** option, of course, together with `--update`.

One of the main advantage of having the `database` execution mode is that to display the information about a bunch of simulations is immediate and, then, almost always much faster than using the `simulation-status` execution mode.
On the other hand, though, the simulation status printed using the database will be referring to some point in time in the past, precisely to when the database was updated.
It is then important to regularly update it and this is possible with two slightly different approaches.

* Specifying a **sleep time** after the `--update` option, the database will be repeatedly updated .
  Such a sleep time is a string *without spaces* with numbers followed by d (days), h (hours), m (minuites) and s (seconds).
  Specifying, for instance, `2h30m`, the database will be updated every two hours and half.

* Specifying an **update time** after the `--update` option, the database will be updated once per day, always at the same time.
  Such an update time has to be provided in the format `hh:mm:ss` with 24h format for hours (seconds or minutes and seconds can be omitted).
  Specifying, for instance, `07:30`, the database will be updated every day at half past seven in the morning.

If you decide to use one of these two features, it can be useful to run `BaHaMAS` in background and, for example, in a screen session, to avoid it to be killed when closing the ssh connection to the cluster and/or the terminal.

#### Report and show from the database

One of the most useful features of `BaHaMAS` for large projects is, without any doubt, the **`--report`** option of the `database` execution mode.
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
At the end of the report, the user is encouraged to use the **`--show`** option of the database mode to display a set of simulations.
This line is printed either in green, if the database did not encounter any problem, or in red, if something to be investigated was found.

The **`--show`** option allows to display groups of simulations exactly as classified in the report.
It interactively asks the user which group shall be displayed and the user has to pick up one from a list of alternatives.

The typical pattern to regularly check the simulations of an ongoing project is to keep the database reasonably updated and, then, to look at the report from time to time (e.g. once a day).
In case of red light, the `--show` option is used to quickly find the problematic runs and the user can handle *hundrends* of simulations with not so much work!

<a href="#top">Go to top :arrow_up:</a>

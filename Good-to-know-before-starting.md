If you think that `BaHaMAS` could help you in your daily work, it is probably worth giving it a try.
As user, there are some aspects you should keep in mind before starting.
They are summarised in the following.

* `BaHaMAS` has been developed for **Linux only**.
If the supercomputer you need to work on has a different operative system, you probably cannot take advantage of our software.

* **Coloured output** plays a central role in `BaHaMAS`. 
It is not only matter of aesthetics, but often colours have a meaning.
Thus, if you decide to disable colours in the setup phase, consider that you will loose some functionality, too.
If you are colour-blind, we sincerely apologise, but we do not have an alternative for you, at the moment, to entirely use our software.

* Changes to the code can happen at any stage and its structure could change in the future, especially to accommodate new needs.
Therefore, this documentation as well cannot be considered as final.
The main ideas will probably not change, but some aspects may be modified.
Although we try to keep this Wiki up-to-date it could happen to have (temporary) inconsistencies between what the code does and what you find described here.
This is usually due to the unreleased changes that you find summarised in the `CHANGELOG.md` file.
If so, we apologise for that, but everything should then become again up-to-date at the following release when the Wiki is completely reviewed.

* `BaHaMAS` has few **system requirements** which needs to be fulfilled and which are automatically checked.

  | Command | Required version | Date of release |
  | :-----: | :--------------: | :-------------: |
  | [git](https://git-scm.com)                 | `1.8.5` | 30.10.2013 |
  | [bash](https://www.gnu.org/software/bash/) | `4.4.0` | 24.02.2016 |
  | [awk](https://www.gnu.org/software/gawk/)  | `4.1.0` | 10.05.2013 |
  | [sed](https://www.gnu.org/software/sed/)   | `4.2.1` | 26.07.2009 |
  
  Moreover, some [GNU coreutils](https://www.gnu.org/software/coreutils/coreutils.html) tools are used (e.g. `sort -V`) and a reasonably recent version of them should be installed.
  Also [tput](http://linuxcommand.org/lc3_adv_tput.php) is used, but it should be supplied with most Linux distributions.
  Consider that no particular check about the availability of these tools is implemented in the code and, therefore, `BaHaMAS` could stop running in an unexpected way if some of them is missing.
  Setting up `BaHaMAS`, either `dialog` or `whiptail` shall be available, but it is rarely not the case.
  At the moment, we recognise that the part of the code checking for required tools is not really complete (that is why we wrote here which are the main needed commands and maybe we forgot some...), but we have already planned some work about it.
* Even if we try to stay as general as possible in our implementation, especially regarding the user input, this is *still* not true everywhere.
We highly encourage you to avoid spaces whenever it is possible (like in names of files and of folders).
After all, this is not a so bad habit.



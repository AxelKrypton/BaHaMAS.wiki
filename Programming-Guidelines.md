- [Before starting](#before-starting)
- [Existing flow rules](#existing-flow-rules)
- [Programming Guidelines: Important not to forget](#programming-guidelines-important-not-to-forget)
- [Refactoring or adding new code](#refactoring-or-adding-new-code)

### Before starting

If you plan to become a new developer of `BaHaMAS`, be sure to invest some time before start changing the code. In particular, go through the following preparation list, which will give you some discipline to better act on the code at a later stage.

* You must not be a bash guru to change some `BaHaMAS` code. However, it is encouraged to have some confidence with Bash. You can refer to [this bash lecture](https://github.com/AxelKrypton/Bash_lecture_2020), which by the way was offered by the same author of `BaHaMAS`.
* Although this is not 100% adopted in `BaHaMAS`, have a look to [the Google shell style guide](https://google.github.io/styleguide/shellguide.html): You will find lots of wisdom there.
* Exploring the existing code is probably the best way to start. Read this Wiki in detail and refer to the [[code structure description|Code-Structure]] before/while reading the code.

### Existing flow rules

* `BaHaMAS` is distributed under the `GPLv3` licence and, hence, you need to keep the initial comment in the beginning of each file up-to-date, especially about the copyright statements. You can setup some [git hooks](https://github.com/AxelKrypton/GitHooks) to automatically check aspects like this at commit-time. The License notice file for header check must contain the following block of text (you can copy and paste it into a local file, but do not stage it).
  ```
   #  This file is part of BaHaMAS.
   #
   #  BaHaMAS is free software: you can redistribute it and/or modify
   #  it under the terms of the GNU General Public License as published by
   #  the Free Software Foundation, either version 3 of the License, or
   #  (at your option) any later version.
   #
   #  BaHaMAS is distributed in the hope that it will be useful,
   #  but WITHOUT ANY WARRANTY; without even the implied warranty of
   #  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
   #  GNU General Public License for more details.
   #
   #  You should have received a copy of the GNU General Public License
   #  along with BaHaMAS. If not, see <http://www.gnu.org/licenses/>.
  ```
* BaHaMAS developers use [`gitflow` branching model](https://nvie.com/posts/a-successful-git-branching-model/) and you are required to do the same. You can use the [AVH edition](https://github.com/petervanderdoes/gitflow-avh) of the `git-flow` plugin to automatically work in your terminal. If you never used `gitflow` branching scheme before, you'll probably discover something very interesting here.

### Programming Guidelines: Important not to forget

Every developer has its style and it is hard to change it when it comes to writing new code. However, contributing to an existing code-base requires to adapt and the most important rule to follow is to **be consistent with what you find in the code-base** (e.g. how to declare functions, where to place keywords like `then` or `do`, etc.). Here below you find a not exhaustive list of rules that must be respected.

* Use camel style naming scheme. Variables should start with a lower-case letter (e.g. `myLocalVariable`), while functions with an upper-case one (e.g. `MyNewFunction`).
* There are few known exceptions, where an underscore is accepted in names.
  * Global variables are all starting with the same prefix, e.g. `BHMAS_executionMode`.
  * Sub-parser function names have the execution mode as suffix separated by an underscore.
* Except for argument parameters and special bash parameters, **always use curly braces in parameter expansions**. Write then e.g. `${myLocalVariable}` and `$1` or `$@`.
* **Quote wisely.** You should master shell expansion and hence be aware about when e.g. word splitting takes place. Often you want to prevent it quoting your expressions.
* Prefer single quotes if not otherwise needed in the quoted expression.
* All output to `stdout` and `stderr` should be done using the `cecho` function. Never use `echo` or `printf` for this purpose. If you need to print from a function to capture such an output calling it in a command expansion, then you probably do not want to use `cecho` there. Use `printf`, instead. Never use `echo` at all.
* Keep in mind that the following shell options are activated and, hence, you need to adjust your programming accordingly! Be sure to understand them in detail.
  * `nounset`, `errexit` and `pipefail`;
  * `extglob`, `nullglob` and `dotglob`.
* Never hard-code exit codes to terminate `BaHaMAS`. Constant global variables containing exit codes exist and must be used. If you want to return _success_ or _failure_ from a function, instead, feel free to use 0 or 1, respectively.
* `BaHaMAS` has by now lots of global variables. However, most of them are `readonly` and you should have a good reason to add a global not-constant variable. Global constant variable should not be abused, but are not hurting either.
* All functions must be marked as `readonly`. This is the reason why the function `MakeFunctionsDefinedInThisFileReadonly` is called at the end of all sourced files. Keep this in mind if you add a new file.

### Refactoring or adding new code

* Try to limit braking changes for users. In any case, all changes that are somehow relevant for the user deserve to be mentioned in the CHANGELOG file.
* Keep in mind that renaming `setup` variables is automatically a breaking change for the users.
* If you add new features or improve/change existing one, always keep an eye on documentation. The Wiki pages are pretty abstract and general and, hence, it might be unnecessary to change them frequently (try to respect this idea). On the other hand, each manual page of execution modes must be kept up-to-date. You will find further instructions in the README file in the manual pages folder. **Read it carefully to know what to do!**
* **Strive to respect the [[philosophy behind the code|Home#the-philosophy-behind-the-code]].** If you notice that something can be improved, feel free or rather morally obliged to change it. If you really have no time for that, open an issue describing your idea in a way that any other developer can take over the work at a later stage.

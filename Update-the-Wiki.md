### A pattern to follow

Updating the Wiki might sound like a very natural task: You either open a file and change it or work directly in the browser. Despite this is exactly the correct way to go, it is not hard to realize that, on one hand, the developer would like to keep the Wiki up-to-date on the way from one `BaHaMAS` version to the other but, on the other, it would be nice for the user using a stable version of `BaHaMAS` to have a Wiki _in-sync_ with its software.

We did not come up with a completely satisfactory pattern, but at least we devised a way to have different Wiki versions in the Wiki history and, in principle, be able to go back to previous to the last one. The main advantage is that it is possible to create the Wiki for the next release without changing that visualized in the browser. Here the core idea, which is after all a simplified version of the gitflow branching model.

* In the Wiki repository there are two branches: A `master` one and a `next-release` one.
* Only finished versions of the Wiki are merged into the `master` branch and pushed after a `Wiki-X.Y.Z` tag has been created.
* Any new change to the Wiki is done on the `next-release` branch, which will then go ahead of the `master` till a new `BaHaMAS` release is drafted. At that point a merge into the `master` and a tag on it are created and the master is updated remotely.
* The `next-release` branch has also to be in the remote repository, so that all developer can constantly work on the most recent Wiki version.
* The analog of a bug-fix in gitflow pattern is equivalent in moving the tag forward on the master. Not ideal, but neither a big-deal.

There is a drawback in the pattern above. In the browser on GitLab, only the Wiki `master` branch is displayed and there is at the moment no possibility to switch branch or tag here. Hence, the user that would like to navigate in the Wiki history or the developer who would like to display the `next-release` Wiki must do it cloning the Wiki locally and using git functionalities on the local machine.

### How to still edit in the browser?

Any new developer that reads the pattern above could be very disappointed, since there is no room in the flow above for any modification in the `BaHaMAS` Wiki directly in the browser, since this would be done on the `master` branch. Indeed, this is true. However, it is plenty of tools to locally preview Markdown files and to work in the browser is not strictly necessary. Still, any developer can create a Wiki private project on their GitLab account and use it to work on the `BaHaMAS` next release Wiki. Pulling from and pushing to this Wiki repository from a local clone of that of `BaHaMAS` and vice-versa it is possible to cope with any wish.
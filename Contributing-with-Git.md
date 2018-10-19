This page describes that basic workflow for making changes to the code in the [GRASP 2018 repository](https://github.com/compas/grasp2018).


## Working on forks

Every developer should work on their own **fork** of the code.
This means creating copy of the main GRASP repository under your own user.

This allows different developers to work independently, without interfering with
each other's work.
Once the work is ready to merged into the main repository,
GitHub allows changes to be easily merged **upstream** (i.e. to the original repository) via [**pull requests**](https://help.github.com/articles/about-pull-requests/).

To create a fork, navigate to [the CompAS grasp2018 repository](https://github.com/compas/grasp2018) and click on the "Fork" button in the top right corner:

![](https://github.com/compas/grasp2018/wiki/images/compas-create-fork.png)

Once you have create a fork, you can **clone** it (i.e. download it) to your own computer
with `git clone`. To easily get the URL, click on the green "Clone or download" button
on your fork:

![](https://github.com/compas/grasp2018/wiki/images/compas-clone-repo.png)

You are now ready to make changes to the code and **push** (upload) the the changes
to your own copy of the repository on GitHub.

**NB!** This guide does not cover how to work on the code in your own repository.
If you are a Git and GitHub novice, please consider going through [GitHub's 10 minute "Hello World" tutorial](https://guides.github.com/activities/hello-world/).
For more resources, see the [Resources for Git](#resources-for-git) section below.


## Proposing changes to the upstream

Once you have prepared a **branch** with a code change that is ready to be merged
into the main GRASP repository, and you have **push**ed (uploaded) that to GitHub,
you need to open a [**pull request**](https://help.github.com/articles/about-pull-requests/)
from your forked repository to the original repository.

To do that, on your fork, find and select the branch your want to merge with the upstream repository:

![](https://github.com/compas/grasp2018/wiki/images/compas-select-branch.png)

Next, click on the "New pull request" button, to open up an interface to prepare the pull request:

![](https://github.com/compas/grasp2018/wiki/images/compas-new-pull-request.png)

The pull request interface will look like this:

![](https://github.com/compas/grasp2018/wiki/images/compas-open-pull-request.png)

* Make sure that "base fork" in the top left is `compas/grasp2018`.
* Make sure that "base" is `master`.
* Pick a descriptive title for the pull request.
* Preferably, also write a brief summary of the changes, especially if the changes are non-trivial.

One you have filled it all out, open a pull request by clicking on the gree "Create pull request" button.

_See the [GitHub Help page on Pull Requests](https://help.github.com/articles/about-pull-requests/) for more information._


## Resources for Git

If you are new to Git, you should use one of the following resources together with the [quickstart section on this page](#quickstart) to get started. Each of these should be complete on their own, but it might be helpful to refer to the other resources if something is confusing in whichever one you chose as your primary resource.

* The [Git homepage](https://git-scm.com/) contains a lot of useful and and well-presented
information on how to install and use Git on different operative systems and introduces the
various Git commands. It includes a reference manual and the excellent [Pro Git
book](https://git-scm.com/book/en/v2) -- if you have not used Git before then the first two
chapters of the latter are a recommended reading.

* Similarly, the [Atlassian Git tutorials](https://www.atlassian.com/git/tutorials) are a good
resource, with the "Beginner" and "Getting started" sections a good read for those who are
new to Git.

* Via googling you can also find various more concise (but less detailed) articles and references covering the basic terminology and workflow, such as:
  - [GitHub For Beginners: Don’t Get Scared, Get Started](https://readwrite.com/2013/09/30/understanding-github-a-journey-for-beginners-part-1/)
  - [git - the simple guide](https://rogerdudler.github.io/git-guide/)

* If you find cheat sheets useful, then there are tons of these out there:
  - [Git Cheat Sheet from Tower developers](https://www.git-tower.com/blog/git-cheat-sheet)
  - [GitHub Git Cheat Sheet](https://services.github.com/on-demand/downloads/github-git-cheat-sheet.pdf)

* GitHub also has [a "Hello World" tutorial](https://guides.github.com/activities/hello-world/).

Git itself is a command line tool, but there are numerous helpful graphical user interface
(GUI) frontends to it. Git comes with built-in GUI tools for committing (`git-gui`) and
browsing (`gitk`), but there are various other programs e.g.
[GitKraken](https://www.gitkraken.com/) and [GitHub Desktop](https://desktop.github.com/)
(the latter is Windows & macOS only). A more thorough list can be found here
<https://git-scm.com/downloads/guis>.

Additionally, since Git is widely used, many questions regarding Git usage are already
answered on [StackOverflow](https://stackoverflow.com/questions/tagged/git), and can usually
be found via googling.

**ProTip for Git novices:** take a few minutes to read [chapter 1.3 "Getting Started - Git Basics" from the Pro Git book](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics).
It explains the basic concepts and terminology, which will significantly help you understand what is going on as you run the various Git commands.

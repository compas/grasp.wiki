This page describes the basic workflow for making changes to the code in the [GRASP 2018 repository](https://github.com/compas/grasp2018).

* [Introduction](#introduction)
* [Working on forks](#working-on-forks)
* [Proposing changes to the upstream](#proposing-changes-to-the-upstream)
* [Resources for Git](#resources-for-git)

## Introduction

The GRASP code is now [version controlled](https://en.wikipedia.org/wiki/Version_control) with Git.
A Git **repository** stores all the source files and the _full history of changes_.
It can also store multiple versions of the code simultaneously via [**branches**](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell).

Working on the code technically involves three different repositories.
Two of them are **remote repositories** , hosted on GitHub, and one is **local**.
They are:

1. The official CompAS repository `compas/grasp2018` (https://github.com/compas/grasp2018)

   This contains the official version of the source code. It also functions as the project's website. Only the maintainers have direct access to modify the code in this repository.

2. On GitHub you can create a copy of any repository, called a **fork**, that will live under your own user account (unlike the main repository, which lives under the CompAS organization account).

   Examples of [forks of the `compas/grasp2018` repository](https://github.com/compas/grasp2018/network/members) are:

   - `cffischer/grasp2018`: https://github.com/cffischer/grasp2018
   - `mortenpi/grasp`: https://github.com/mortenpi/grasp

   On the fork, which is your own personal separate copy of the main repository, you can freely make any modifications to the code you wish.

   Once you have updated your version of the code on your fork, you want to incorporate the changes into the main CompAS repository.
   For that the maintainers have to **pull** your changes into the main repository. See the ["Proposing changes to the upstream"](#proposing-changes-to-the-upstream) section for more details on this.

   <!--For more information about forks, including how to create one, see the ["Working on forks"](#working-on-forks) section below.-->

3. Finally, to actually compile and edit the code, including make modifications to the repositories, you need a _local copy of the repository_ on your own computer. You normally interact with the repositories using the `git` command line program on your computer.

   To download the remote repository from GitHub to your computer, you **clone** it with `git clone`. This creates a directory which is the _local copy_ of the repository,
   containing a copy of all the information from the remote repository.

   You will then use `git` to modify the code in your local repository.
   But you then also have to explicitly **push** the changes back to the remote repositories living on GitHub.

So, with that in mind, the basic idea of how to merge your modifications with the offical code is to:
(1) make your changes locally in your local copy of the repository,
(2) _push_ your changes to _your fork_ of the main repository,
and (3) ask the maintainers to incorporate the changes into the official repository.

This is a very high level overview of how one makes changes to the repository. I suggest you refer back to this as you start playing around with various `git` commands.

But to actually get started with coding:

1. Make sure you have `git` installed on your computer and you are comfortable with the basic operations.

   Note that this page does not cover basic Git usage (e.g. setup, how to clone a repo, commit changes) -- there are so many good resources already available.

   For the basics, you can start with  the 10-minute tutorial on GitHub, "Git Handbook" (https://guides.github.com/introduction/git-handbook/). It covers the basic Git commands necessary to get started with Git on your computer.

   Also, see the ["Resources for Git"](#resources-for-git) section at the end of this page.

2. Once you have `git`, hop over to the ["Working on forks"](#working-on-forks) section, fork and clone the repository, and get coding!


## Working on forks

Every developer should work on their own **fork** of the repository.
That is, instead of directly working in the CompAS/grasp2018 repository, you work on a copy of the main GRASP repository under your own user account on GitHub.

This allows different developers to work independently, without interfering with
each other's work.
Once the work is ready to be merged into the main repository,
GitHub allows changes to be easily merged **upstream** (i.e. into the original repository) via [**pull requests**](https://help.github.com/articles/about-pull-requests/).

To create a fork, navigate to [the CompAS grasp2018 repository](https://github.com/compas/grasp2018) and click on the "Fork" button in the top right corner:

![](https://github.com/compas/grasp2018/wiki/images/compas-create-fork.png)

Once you have created a fork, you can **clone** it (i.e. download it) to your own computer
with `git clone`. To easily get the URL, click on the green "Clone or download" button
on your fork and copy the URL there.

_**Note:** you need to have Git set up locally on your computer, and make sure you understand how to authenticate with GitHub. See ["Set up git" in GitHub Help](https://help.github.com/articles/set-up-git/) for more information._

![](https://github.com/compas/grasp2018/wiki/images/compas-clone-repo.png)

You are now ready to make changes to the code and **push** (upload) the changes
to your own copy of the repository on GitHub.

**NB!** This guide does not cover how to work on the code in your own repository.
If you are a Git and GitHub novice, please consider going through [GitHub's 10-minute article on Git and GitHub](https://guides.github.com/introduction/git-handbook/).
For more resources, see the [Resources for Git](#resources-for-git) section below.


## Proposing changes to the upstream

Once you have prepared a **branch** with a code change that is ready to be merged
into the main GRASP repository, and you have **push**ed (uploaded) that to GitHub,
you need to open a [**pull request**](https://help.github.com/articles/about-pull-requests/)
from your forked repository to the original repository.

To do that, on your fork, find and select the branch you want to merge with the upstream repository:

![](https://github.com/compas/grasp2018/wiki/images/compas-select-branch.png)

Next, click on the "New pull request" button, to open up an interface to prepare the pull request:

![](https://github.com/compas/grasp2018/wiki/images/compas-new-pull-request.png)

The pull request interface will look like this:

![](https://github.com/compas/grasp2018/wiki/images/compas-open-pull-request.png)

To create a good pull request:

* Make sure that "base fork" in the top left is `compas/grasp2018`.
* Make sure that "base" is `master`.
* Pick a descriptive title for the pull request.
* Preferably, also write a brief summary of the changes, especially if the changes are non-trivial.

Once you have filled it all out, open a pull request by clicking on the green "Create pull request" button.

_See the [GitHub Help page on Pull Requests](https://help.github.com/articles/about-pull-requests/) for more information._



## Resources for Git

If you are new to Git, you should use one of the following resources to get started. Each of these should be complete on their own, but it might be helpful to refer to the other resources if something is confusing in whichever one you chose as your primary resource.

* The [Git homepage](https://git-scm.com/) contains a lot of useful and well-presented
information on how to install and use Git on different operative systems and introduces the
various Git commands. It includes a reference manual and the excellent [Pro Git
book](https://git-scm.com/book/en/v2) -- if you have not used Git before then the first two
chapters of the latter are a recommended reading.

* [Tutorials Point](https://www.tutorialspoint.com/git/index.htm) has pretty extensive Git tutorials.

* Similarly, the [Atlassian Git tutorials](https://www.atlassian.com/git/tutorials) are a good
resource, with the "Beginner" and "Getting started" sections a good read for those who are
new to Git.

* Via googling you can also find various more concise (but less detailed) articles and references covering the basic terminology and workflow, such as:
  - [GitHub For Beginners: Don’t Get Scared, Get Started](https://readwrite.com/2013/09/30/understanding-github-a-journey-for-beginners-part-1/)
  - [git - the simple guide](https://rogerdudler.github.io/git-guide/)

* If you find cheat sheets useful, then there are tons of these out there:
  - [Git Cheat Sheet from Tower developers](https://www.git-tower.com/blog/git-cheat-sheet)
  - [GitHub Git Cheat Sheet](https://services.github.com/on-demand/downloads/github-git-cheat-sheet.pdf)

* GitHub has a short (10-minute read) ["Git Handbook"](https://guides.github.com/introduction/git-handbook/).

* GitHub also has [a "Hello World" tutorial](https://guides.github.com/activities/hello-world/).

* There is also a [Git quickstart guide](https://github.com/compas/grasp2k/wiki/Contributing#quickstart) on the old GRASP2K wiki. Do note that the URLs are out of date there.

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

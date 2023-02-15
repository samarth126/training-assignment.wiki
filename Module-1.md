# GITHUB

Git is a distributed version control system that allows users to manage and track changes to files over time. Here are some key points about Git:


1. Git allows for decentralized development, with each user having a complete copy of the repository.
1. Git uses a system of snapshots to track changes to files over time, rather than just differences between versions.
1. Git allows for easy collaboration and sharing of code between developers.
1. Git has a command line interface, as well as various graphical user interfaces and third-party tools.





## Getting started Configuration - Git config-

Config changes can be done on the 3 following levels -

LOCAL --> `--local`

SYSTEM --> `--system` ->

GLOBAL --> `--global` ->

**Local configuration:** Local configuration applies to a specific Git repository. You can set local configuration options by running the git config command from within a repository. Local configuration options are stored in a file called .git/config in the root directory of the repository.

**Global configuration:** Global configuration applies to a specific user account on a specific machine. You can set global configuration options by running the git config command with the --global option. Global configuration options are stored in a file called .gitconfig in the user's home directory.

**System configuration:** System configuration applies to the entire Git installation on a specific machine. You can set system configuration options by running the git config command with the --system option. System configuration options are stored in a file located in the Git installation directory.

_Main prefix for all git configuration command_ `git config`


Git config is a command in Git that allows you to set configuration options for your Git installation, repository or user account.

The Git configuration file is a text file that stores configuration options such as user name, email address, default text editor, default merge tool, and more. By setting the Git configuration options, you can customize your Git workflow and make it more efficient.

The Git config command can be used to set, get and list Git configuration options. For example, to set your name and email address in Git, you can use the following commands:

Setting-up name and email id -->

`$ git config --global user.name "John Doe"`

`$ git config --global user.email johndoe@example.co`

**Basic Client Configurations-**

Commands related to git editors-

<img width="388" alt="image" src="https://user-images.githubusercontent.com/69083072/219010532-3cf16a63-0fcb-44a2-80be-f38a4453834f.png">

**Merge tool-**

In the event of a merge conflict, Git will launch a "merge tool." -

`git config --global merge.tool kdiff3`


**Colors in Git->**

Git supports colored terminal output which helps with rapidly reading Git output. You can customize your Git output to use a personalized color theme. The git config command is used to set these color values.

`$ git config --global color.ui false`

 In addition to color.ui, there are many other granular color settings. Like `color.ui` -
* normal
* black
* red
* green
* Yellow
* blue
* magenta
* cyan
* white

**Aliases**

You may be familiar with the concept of aliases from your operating system command-line; if not, they're custom shortcuts that define which command will expand to longer or combined commands

Aliases save you the time and energy cost of typing frequently used commands. Git provides its own alias system. A common use case for Git aliases is shortening the commit command. Git aliases are stored in Git configuration files. This means you can use the git config command to configure aliases.

`git config --global alias.ci commit`

## Repository

**You typically obtain a Git repository in one of two ways:**

* You can take a local directory that is currently not under version control, and turn it into a Git repository, or

* You can clone an existing Git repository from elsewhere.

In either case, you end up with a Git repository on your local machine, ready for work.

-> first go to the local directory where you wanna set up the project 

run `git init` to initialize the git

<img width="471" alt="image" src="https://user-images.githubusercontent.com/69083072/219033226-2bb5879d-33eb-4e60-89c6-b048292154ed.png">

**Cloning an Existing Repository-**

If you want to get a copy of an existing Git repository — for example, a project you’d like to contribute to — the command you need is git clone

`$ git clone https://github.com/libgit2/libgit2`

<img width="575" alt="image" src="https://user-images.githubusercontent.com/69083072/219033707-f2797947-6caa-4c68-89ab-d38c03b6ae3a.png">

## Commit

In Git, a commit is a snapshot of the changes made to the files in a Git repository at a specific point in time. A commit records the changes made to the files and also includes a commit message, which is a brief description of the changes.

When you make changes to the files in a Git repository, you can stage the changes using the git add command. Staging the changes means that you have told Git that you want to include the changes in the next commit. You can then create a commit using the git commit command, which will take all the changes that have been staged and save them as a new snapshot in the Git repository.

A commit has a unique identifier called a SHA-1 hash, which allows you to reference the commit in Git commands and see the history of changes made to the repository. The commit message is also important because it provides context for the changes that were made.

Here is an example of how to create a commit in Git:
## Stages of a file 

**1. Untracked** --> 

**1. Staged** --> 

**1. Tracked & Modified/Dirty** --> These files are present in your last snapshot, they as well as the newly staged files they can be modified, unmodified, or staged. 
A tracked file is a file that has been previously committed to the repository, and Git is currently aware of its existence and tracks any changes made to it. On the other hand, an untracked file is a file that is not yet part of the repository, and Git is not currently tracking any changes made to it.


## .gitignore


## Diffing


## Branching


## Log command


## Reset and Revert


## Cherry Pick
## Merge conflicts
## Stashing
## Remote
## Pull & Push
## GitHub & GitLab
## Merge Request
## Pull Request
## Forking
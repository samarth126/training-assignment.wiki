# GITHUB

Git is a distributed version control system that allows users to manage and track changes to files over time. Here are some key points about Git:


1. Git allows for decentralized development, with each user having a complete copy of the repository.
1. Git uses a system of snapshots to track changes to files over time, rather than just differences between versions.
1. Git allows for easy collaboration and sharing of code between developers.
1. Git has a command line interface, as well as various graphical user interfaces and third-party tools.





## Getting started Configuration - Git config-

Config changes can be done on the 3 following levels -

LOCAL --> `--local`

SYSTEM --> `--system` 

GLOBAL --> `--global` 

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

* Make changes to the files in the Git repository.

here we added a new file called trial.txt on our local working directory -

<img width="576" alt="image" src="https://user-images.githubusercontent.com/69083072/219263776-71d4fb14-9d39-4ea5-86f4-243d906fcb3d.png">

* Stage the changes using the git add command. For example, git add trial.txt will stage changes made to the trial.txt file. (but we run `git add --all` to add all the files )

<img width="466" alt="image" src="https://user-images.githubusercontent.com/69083072/219264204-ec926088-080b-4621-8bfd-a47b01c3ce56.png">

* Create a commit using the git commit command. For example, git commit -m "Add new feature" will create a new commit with the commit message "Add new feature".

as we can see in git status that we changed a file-
<img width="498" alt="image" src="https://user-images.githubusercontent.com/69083072/219264331-7f0a2d81-7864-4d85-a37c-14e5ee16b296.png">

Now let's commit -

<img width="659" alt="image" src="https://user-images.githubusercontent.com/69083072/219264530-71987fec-c262-4558-9eb8-c4512b85f37a.png">

## Stages of a file -

The 3-layer architecture of git files-

<img width="524" alt="image" src="https://user-images.githubusercontent.com/69083072/219264741-c9e8a9a5-d62d-4883-a76e-5b632f3f6a55.png">

**1. Untracked Files** --> 

* Untracked files are files in your Git repository's working directory that Git is not currently tracking.
* When you create a new file in your working directory, Git does not automatically start tracking it.
* Git will not include untracked files in commits or other Git operations, unless you explicitly tell it to do so.
* You can use the git status command to see which files are currently untracked in your working directory.
* Untracked files will be listed under the "Untracked files" heading when you run git status.
* To start tracking an untracked file, you can use the git add command to stage it for commit.
* Once a file has been staged, Git will start tracking it and it will be included in future commits.

**1. Staged Files** --> 

* Staged files in Git are files that have been marked for inclusion in the next commit.
* When you use the git add command on a file, it moves the file from the working directory to the staging area.
* The staging area is a buffer where you can review the changes you've made before committing them to the repository.
* You can use the `git status` command to see which files are currently staged for commit.
* Staged files will be listed under the "Changes to be committed" heading when you run git status.
* You can use the `git reset` command to unstage a file that you've added by mistake or no longer want to include in the next commit.

**1. Tracked Files** --> 

* These files are present in your last snapshot, and as well as the newly staged files they can be modified, unmodified, or staged. 
* A tracked file is a file that has been previously committed to the repository, and Git is currently aware of its existence and tracks any changes made to it. 
* On the other hand, an untracked file is a file that is not yet part of the repository, and Git is not currently tracking any changes made to it.

Working of these files-

<img width="517" alt="image" src="https://user-images.githubusercontent.com/69083072/219274599-88d7a94e-c76d-4bce-af9c-6424f646c4fa.png">

## .gitignore

In easy language git ignore file helps you IGNORE some files, this is basically a file which tells git what files to be recognized to push on repo and which should not be.-

1) I here created a folder called /Dir and .gitignore file now let's check the git status-

<img width="560" alt="image" src="https://user-images.githubusercontent.com/69083072/219268215-7f4344d1-f673-4f10-bd15-34354dafb6bc.png">

<img width="423" alt="image" src="https://user-images.githubusercontent.com/69083072/219268349-72f4d4d4-72f8-45db-ab2e-6ffe5d268374.png">
 
2) see it shows 2 unstaged files or we can say untracked here as they are not even committed once, now let's add /Dir in git ignore-

<img width="577" alt="image" src="https://user-images.githubusercontent.com/69083072/219268580-2a0a726a-8a0e-4740-a090-44a0a56fa6bd.png">

3) Vallah !! it worked now we cant see the Dir folder in the git status

<img width="436" alt="image" src="https://user-images.githubusercontent.com/69083072/219268723-171e2a3b-a0f7-4da6-8ef9-c3a1cd27b20d.png"> 

4) if you want to remove all files with same extension add `*.exe` now this will ignore all the .exe files in the local directory

## Diffing

--> In easy words Diffing is nothing but a function that takes 2 input dataset and output changes between them.

`git diff` --> this will tell difference between working and staging area

`git diff --staged` --> This will give difference between last commit and staging area

## Branching

In Git, branching refers to the process of creating a new line of development that diverges from the main line (or "master" branch) of a project. Here's an explanation of branching in Git:

Branches in Git are lightweight and can be created and deleted easily.

* When you create a new branch, it starts as a copy of the branch you were on when you created it. This new branch is completely separate from the original branch and changes made in one branch do not affect the other branch.
* The main use case for branching in Git is to work on new features or fixes without affecting the main branch until the changes are ready to be merged.

1) You can use the `git branch` command to view all branches in repo-

<img width="317" alt="image" src="https://user-images.githubusercontent.com/69083072/219273235-e5fd90f7-8ba0-4e0a-b951-bbc0f8bec1e0.png">

2) Now to create a new branch `git branch branchname` let's create a branch called `newone`-

<img width="293" alt="image" src="https://user-images.githubusercontent.com/69083072/219273500-f1cd6a12-dcdc-4c90-9e73-ddaeef3eb6d1.png">

3) Now to point our HEAD to that branch "newone" let's do it with command `git checkout branchname` ->

<img width="284" alt="image" src="https://user-images.githubusercontent.com/69083072/219273841-76fdb06d-87ab-49fc-9565-f6d1958ff619.png">

now as we can see our current working branch is "newone"

4) Now what if we wanted to create the new branch and also switch to it directly so we can use command `git checkout -b quickfix` here we not only created it but also switched to quickfix

<img width="325" alt="image" src="https://user-images.githubusercontent.com/69083072/219274315-a9062c20-580c-4868-b461-67f3f34dd01f.png">


## Log command

The `git log` command is used to display a history of commits in a Git repository. By default, it displays the commit hash, author, date, and commit message for each commit in reverse chronological order (i.e., most recent first).

<img width="413" alt="image" src="https://user-images.githubusercontent.com/69083072/219376213-695187c7-7303-4565-85c1-7b7e8b802bd4.png">

Here are some common options that can be used with the git log command:

`--oneline`: Displays each commit on a single line, using a compact format that includes only the commit hash and the first line of the commit message.

`--graph`: Displays the commit history as a text-based graph, showing the branching and merging of different branches in the repository.

`--author=<name>`: Displays only the commits made by the specified author.

`--since=<date>`: Displays only the commits made since the specified date.

`--until=<date>`: Displays only the commits made until the specified date.

`--grep=<pattern>`: Displays only the commits whose commit message matches the specified pattern.

`--pretty=<format>`: Specifies a custom output format for the log. Some common format placeholders include %h for the commit hash, %an for the author name, %ad for the commit date, and %s for the commit message subject.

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
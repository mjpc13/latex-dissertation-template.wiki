This is a page to explain some basic concepts of Github.

# Basic commands

To use Git, developers use specific commands to copy, create, change, and combine code. These commands can be executed directly from the command line or by using an application like GitHub Desktop or Git Kraken. Here are some common commands for using Git:

- `git clone` creates a local copy of a project that already exists remotely. The clone includes all the project's files, history, and branches.

- `git add` stages a change. What is ¨staging a change¨? Git tracks changes to the developers files, but Git needs to know which changes should be implemented in the next change to the project. This command performs staging, the first part of that two-step process. Any changes that are staged will become a part of the next snapshot and a part of the project's history.

- `git commit` saves the snapshot to the project history and completes the change-tracking process. In short, a commit functions like taking a photo of the staged files (ignoring other modifications not staged). Anything that's been staged with `git add` will become a part of the snapshot with git commit.

- `git pull` updates the local line of development (files in your computer) with updates from its remote counterpart (online files in github). 

- `git push` updates the remote repository (online files in Github) with any commits made locally.

For more information, see the [full reference guide to Git commands](https://git-scm.com/docs).

# Branches

# Issues

# Pull Requests
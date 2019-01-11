# Important Git Commands

## `git checkout`
You can use `git checkout` to jump to any point in time within the repository, which can either be a to a commit, or a branch. This basically changes all of your files to what the files looked like at that point in time.

When you checkout a branch, it jumps to the most recent commit within that branch. For example, running:

`git checkout mvc-refactor` 

would jump to the most recent commit in the mvc-refactor branch in Flokk, assuming that the branch exists whenever you run the command.

When you checkout a commit, you have to specify its commit ID(not sure its real name). Don't worry about this too much, as you most likely have to do it that often. Regardless, it would look like this:

`git checkout b53601e5e055aaf8237fd3e65012654a1bab2659`

## `git commit`

## `git push`

## `git pull`

## `git branch`

## Links to checkout
If you want to learn more about Git commands, or I missed something in this page, here are some links you can check out

[Common Git Commands](http://guides.beanstalkapp.com/version-control/common-git-commands.html)

[Basic Git Commands by Atlassian/BitBucket](https://confluence.atlassian.com/bitbucketserver/basic-git-commands-776639767.html)

Again, I highly recommend you checkout [Learn Git Branching](https://learngitbranching.js.org/) once you're feeling more comfortable with Git. It will fill in a lot of gaps in knowledge you might be confused about and help visualize the Git process, and I myself need to follow it cause even after 1-2 years of using Git, there is a lot of stuff I don't know about.
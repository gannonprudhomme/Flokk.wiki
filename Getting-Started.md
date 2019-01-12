# Getting Started
Following is a walkthrough to how to get the project set up and running, as well as other stuff you'll need to know about.

## Downloading the repository and setting up Git
First, `cd` into the file location of your choice

`cd /users/Gannon/Desktop/Flokk-Copy`

Then, run ```git clone``` to download a copy of the GitHub repository. This not only downloads all of the code that's on GitHub, but it also downloads a folder called `.git` that contains various files related to git, which basically keeps you automatically connected to the repository and thus saves a lot of steps.

`git clone http://github.com/gannonprudhomme/Flokk.git`


Now, all you have to do is connect your actual GitHub account to Git on your computer. If you skipped this step, you could still(in most cases) commit and push to the repository, but your commits wouldn't be connected to your account, and it would make your GitHub commits say they're from some anonymous user.

You should just be able to type your name and email into the git's config. To do this, run

`git config --global user.name "Gannon Prudhomme"`

`git config --global user.email "gannonprudhomme@gmail.com`

Of course, you'll want to enter your information, not mine :). Once you try to interact with the repository, it should prompt you to enter your GitHub password.

## Setting up the workspace
If you don't already have Cocoapods installed, run

`sudo gem install cocoapods`



Once its installed, run `cd Flokk` to enter the folder. Next, in order to make sure you have all of the dependencies downloaded, run

`pod install` and

`pod update`

You will most likely have to add your account in the settings page, as well as change the bundle identifier, which you can basically just make up some name/url, I currently have it as `flokk123`

## Run the project
Once you've done these steps, open `Flokk.xcworkspace` and Build the project to make sure everything is working. If it's not, send me a message on Slack and I'll help you out.

Once everything is up and running, get started running it on your iPhone(I assume you know how to do this already, message me if not) and make an account with Flokk and mess around a bit with it to get familiar with the app and what it can do.

## Switching to the right branch
When you initially clone the repository, you are automatically on the master branch. However at this moment, I am on the `mvc-refactor` branch, where I have basically deleted all of the previous code and am writing it again, this time following the MVC design patterns, as well as implementing unit testing. Likewise, you will also be working on the mvc-refactor branch for the time being. 

Thus, you will want to switch to the `mvc-refactor` branch of Flokk. To do this, when you're in the Flokk folder in Terminal, run

`git checkout mvc-refactor`

To make sure your code is up to date, run

`git pull`

Once we have the mvc-refactor branch implemented to the point that the app is usable, we will _merge_ the `mvc-refactor` branch into the `master` branch, which basically makes the master branch reflect all of the changes within the `mvc-refactor` branch.

## What's next
Check out [Important Git Commands](https://github.com/gannonprudhomme/Flokk/wiki/Important-Git-Commands) to familiarize yourself more with Git commands

Check out [Unit Testing](https://github.com/gannonprudhomme/Flokk/wiki/Unit-Testing) to learn about how we're going to use unit testing and why it's important/how much it will help us
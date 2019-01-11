# Getting Started
Following is a walkthrough to how to get the project set up and running, as well as other stuff you'll need to know about.

## Downloading the repository and setting up Git
First, `cd` into the file location of your choice
`cd /users/Gannon/Desktop/Flokk-Copy`

Then, run ```git clone``` to download a copy of the GitHub repository. This not only downloads all of the code that's on GitHub, but it also downloads a folder called `.git` that contains various files related to git that basically keeps you automatically connected to the repository, which saves a lot of steps.

`git clone http://github.com/gannonprudhomme/Flokk.git`


Now, all you have to do is connect your actual GitHub account to Git on your computer. If you skipped this step, you could still(in most cases) 

## Setting up the workspace
If you don't already have Cocoapods installed, run

`like sudo gem install cocoapods` or something

Once its installed, in order to make sure you have all of the dependencies downloaded run

`pod install` and

`pod update`

You will most likely have to add your account in the settings page, as well as change the bundle identifier, which you can basically just make up some name/url, I currently have it as `flokk123`

## Run the project
Once you've done these steps, open `Flokk.xcworkspace` and Build the project to make sure everything is working. If it's not, send me a message on Slack and I'll help you out.

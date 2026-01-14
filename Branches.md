Branches are again, the localized enviroments. Localized might be a bad description because everyone can access branches(if they can access the repo).

On branches, you can make whatever changes you want, before saving it as a branch commit and sending it off to the branch using the commit button. I highly highly HIGHLY recommend using Github desktop for this portion, although it isn't required.
In your commit, you'll give a description of what the commit did, "weakened spiritualist class for balance". Also give a summary, "Moved the greater summon control skill higher in the tree to weaken early game strength. However, I balanced it by adjusting the numbers in the summon buff and summon lifetime skills".

You might be wondering "how does this circumvent the former dillemna of version control?" It uses live updates from the origin. You can pull and fetch from the origin and the local branch to check for changes. In fact, do this every time you get on, and every time you commit.

Commit FREQUENTLY. Every time you make a major change, you should commit. However ideally, you test every major change you make before committing it. If you finish for the day, commit, mention that the code is untested.

Once you've finished all your commits and your code is FINISHED. Send it over to main via a pull request. Pull requests are requests to merge it with the main code. One of the other two people will look at it, and if it's good, we'll send it through.

Also, don't overload one branch. Keep it local. Don't make like 50 branches that are 2 commits each, "make 1st tier skill tree for spiritualist" but also don't make 1 branch with 100 commits, "make every single still tree for every class".

Moderation is key.

Some other useful things are what makes version control version control. You can reverse commits. By that, I mean that you can literally undo previously made commits in a branch. This allows you to revert to before something broke.
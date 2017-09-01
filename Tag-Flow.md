For this project, we are going to be using a branching structure similar to Git Flow, but is easier to work with, as it keeps the history more organized and has more clear-cut policies. It doesn't have a name, but one that the author was considering was Tag-Flow, so we are now going to be referring to it as Tag Flow.

In Tag Flow, we are going to be having one main branch that will represent the latest developmental phase: **develop**

## Adding Changes

When you need to make a new change,  branch off of develop a new `feature/` branch.

**IMMEDIATELY push that branch to Github.** All members of the team have to see that this issue is being worked on.

Something like `feature/bugfix-database-not-updating` or some such.

The `feature/` branches will always be one of the following types:

    feature/feature-...
    feature/bugfix-...
    feature/idea-...

`feature/feature` branches are for adding a new functionality to the project

`feature/bugfix` branches are for modifying an existing feature, either because something is not working as intended or there is a problem with its design.

`feature/idea` branches are for experimentation! If you want to refactor some code to make it more readable, want to test out a concept for a new feature, just want to put in something cool, don't be afraid to put in a few of these! They will all be reviewed later on, to see if they can be put into a release.

## Finishing Changes

When you are finished with your `feature/` branch, do the following:

1. **Pull** the latest version of develop from the repository.

2. **Rebase** your feature branch to develop and solve any conflicts using:

        git rebase develop <branch>

3. Submit a **Pull Request** to merge your branch onto develop

4. If the pull request is approved, view the Pull Request, select **Rebase and Merge**, and then choose **Delete Branch**

5. If the pull request is not approved, and additional changes are requested, continue to work on your code and post an update message.

Other than **develop**, we also have the branch **master**.  master is used merely as a pointer to which version our deployment system will publish to globalhumanitariansunite.org.  It is to be Fast-forwarded whenever a new release is completed and approved for deployment.
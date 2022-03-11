# General Steps
For the first time (for each repository):
1. Clone the repository to your local directory
2. Create your own branch

For each survey (country+year) assigned:
1. Make sure your own branch is checked out. In other words, you should make all changes on your own branch. **You should never work directly on the master branch**.
2. Write code locally (you should be able to see "track changes" reflected in your GitHub desktop)
3. Commit your code changes
> * Check out [this commit message writing guideline](https://gist.github.com/robertpainsi/b632364184e70900af4ab688decf6f53). In short, in the commit summary section, try to describe briefly (present tense preferred) what the changes are about. In the commit description section, try to document in more detail (if it's not self-explanatory/straightforward).
> * It's a good practice to commit frequently (think of it as saving your process in a game) and try to make each commit about the same task (so it will be easier to re-work those commits if necessary)
4. Push your commit(s) to the remote branch (aka your own branch on the cloud)
> Basically `commit` "records changes to the repository" while `push` "updates remote refs along with associated objects". So the first one is used in connection with your local repository, while the latter one is used to interact with a remote repository.
> Feel free to do step 3 and 4 together
5. Finish coding and quality control of this survey (in other words, everything looks good for your perspective, and you think the code is ready to be merged to the master branch) 
6. Create a pull request, assign a reviewer (Aline) to review
> Note this step should be done on the GitHub website, not in the GitHub desktop.
> In the pull request, try to document the main changes you've made and/or anything particular that you would like to point out to support the review. This should be straightforward since in step 3, you are expected to document in details what changes you have made.
> If this pull request is related to an open GitHub issue, mention it the pull request summary (by adding #{issue number}).
> If there's a conflict warning in your pull request, please use rebase function to align your commit to the latest master version. (see the [guidance on rebase](https://docs.github.com/en/get-started/using-git/about-git-rebase))
8. Await for review comments, make changes if necessary
> If changes are requested, you are expected to start from step 1 again.


# Other resources
- Check out [this official guide](https://guides.github.com/activities/hello-world/) for using GitHub (note that step 1 in this guide has already been completed)
- This guide gives a [primer on Github issues](https://guides.github.com/features/issues/).
- In the future, we may consider adding in more Github features such as [Github Projects](https://docs.github.com/en/github/managing-your-work-on-github/about-project-boards) to aide with project management.


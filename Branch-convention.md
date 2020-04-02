# Our branch convention

## When do i need to create a new branch ?
For each new issue you are doing, you have to make a new branch, **this branch have to respect a name patern:**
issue type, you can retrieve the type list on the [commit convention documentation](https://github.com/Digiox/my-contribution/wiki/Commit-convention)

type-issueRef-yourName

**Ex:**

feat-#20-Digiox

fix-#23-Tony

For each branch you are creating, you need to start from the master branch.µ

**Ex:**

_I need to make the issue #34_

1. I pull the master, to be sure i have the last version of the app
2. I make a new branch `git checkout -b "fix-#34-Digiox`
3. I do the work
4. I commit and push my changes
5. I start a pull request

_Now, i need to make the issue #35_

1. If my pull request has been already accepted, i pull the master again, if not, i move on my local master branch.
2. I make my new branch from the master branch
3. I do the work
4. I commit and push my changes
5. I start a pull request

### Why ?
If you make the branch feat-#35-Digiox from the branch fix-#34-Digiox, when you are going to push the last branch, you will push the changes you made on the both branches.
If you are following the convention above, each branch is going to have the changes related to it's issue.
Then we can merge exactly the feature or the fix we want to add to the master branch.
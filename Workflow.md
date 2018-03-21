#### Workflow
Our repository has two branches;
1. Master: We use this for parts of the project that are finished. 
2. active-development: we use this one during the sprint.

The workflow that we will use is fairly simple (see explanation below this list):

1. Clone the repo to your local machine.
- `git clone https://github.com/KeesVerweij/Molveno-Restaurant-system.git`

> For each feature, change, bugfix you work on, you make your own branch. This avoids code conflicts.  
After your work is done (DoD), you merge your branch back into develop. Steps:
 
2. Check out a new "feature branch" (e.g. feature-update-readme).
- `git checkout -b feature-branch`
3. make changes
4. stage and commit changes
- `git add <filename>` or `git add *`
- `git commit -m "Commit Message"`
5. Push your feature branch to Github.
- `git push origin <branch-name>`
6. Create a pull request to active-development
7. Reviewer checks the work
8. If necessary make any requested changes and repeat steps 3 - 4
9. The pull request is then merged into the active-development branch and the feature branch is deleted from the GitHub repo (and locally).
- `git branch -d <branch-name>`
10. When development is finalized after a sprint repeat steps 4 - 7 to merge the active-development branch into the master branch (without deleting it).

![](https://raw.githubusercontent.com/KeesVerweij/Molveno-Restaurant-system/master/Workflow.png)
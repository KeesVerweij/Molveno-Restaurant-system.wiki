#### Workflow

Inspired by [this](https://code.tutsplus.com/tutorials/how-to-collaborate-on-github--net-34267). where a more general workflow for contributing to GitHub projects can be found.

**handy links:**
>[try GitHub beginner tutorial](https://try.github.io)

>[good and simple overview of git](http://rogerdudler.github.io/git-guide/)

>[git commands cheatsheet](http://rogerdudler.github.io/git-guide/files/git_cheat_sheet.pdf)

Our repository has two branches;
1. Master: We use this for parts of the project that are finished. 
2. active-development: we use this one during the sprint.

The workflow that we will use is fairly simple (see explanation below this list):

1. Clone the repo to your local machine.
- `git clone https://github.com/KeesVerweij/Molveno-Restaurant-system.git` 
2. Check out a new "feature branch" (e.g. feature-update-readme).
- `git checkout -b feature-branch`
3. make and add changes
- `git add <filename>` or `git add *`
4. commit changes
- `git commit -m "Commit Message"`
3. Push your feature branch to Github.
- `git push origin <branch-name>`
4. Create a pull request to active-development
5. reviewer checks the work and asks for changes where neccisary 
6. Make any requested changes.
7. The pull request is then merged into the active-development branch and the feature branch is deleted from the GitHub repo (and locally).
- `git branch -d <branch-name>`
8. When development is finalized after a sprint repeat steps 4 - 7 to merge the active-development branch into the master branch (without deleting it).

![](https://raw.githubusercontent.com/KeesVerweij/Molveno-Restaurant-system/master/Workflow.png)
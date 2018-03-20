#### Workflow

Inspired by [this](https://code.tutsplus.com/tutorials/how-to-collaborate-on-github--net-34267). A more general workflow can be found there.

Our repository has two branches;
1. Master: We use this for parts of the project that are finished. 
2. active-development: we use this one during the sprint.

The workflow that we will use is fairly simple (see explanation below this list):

1. Clone the repo to your local machine.
- `git clone https://github.com/KeesVerweij/Molveno-Restaurant-system.git` 
2. Check out a new "feature branch" and make changes (e.g. feature-update-readme).
- `git checkout -b feature-branch`
3. Push your feature branch to Github.
4. Create a pull request to active-development.
6. Make any requested changes.
7. The pull request is then merged into the active-development branch and the feature branch is deleted from the GitHub repo (and locally).
8. When development is finalized after a sprint repeat steps 4 - 7 to merge the active-development branch into the master branch (without deleting it).

![](https://raw.githubusercontent.com/KeesVerweij/Molveno-Restaurant-system/master/Workflow.png)
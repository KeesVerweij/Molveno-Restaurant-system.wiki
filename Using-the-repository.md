#### Workflow

source for this articles comes from [here](https://code.tutsplus.com/tutorials/how-to-collaborate-on-github--net-34267). A more general workflow can be found there.

The _general_ workflow that GitHub supports is fairly simple (see explanation below this list):

Our repository has two branches;
1. Master: We use this for parts of the project that are finished. 
2. active-development: we use this one during the sprint.

1. Clone the repo to your local machine.
2. Check out a new "topic branch" and make changes.
3. Push your topic branch to your local repository.
4. Use the diff viewer on GitHub to create a pull request via a discussion.
6. Make any requested changes.
7. The pull request is then merged (usually into the master branch) and the topic branch is deleted from the upstream (target) repo.

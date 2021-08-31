## Branching

This repository follows a "[Github Flow](https://guides.github.com/introduction/flow/)" model.  Essentially, every feature or code change needs to be made on a branch that looks something like `feature/name-of-new-feature`.  When the code changes are complete, a commit should be made and then pushed up to this repository.  When the feature branch is done, a pull request should be made to the main branch, which will be approved by one of the repository owners.

An example workflow using the Github Flow:

```
git checkout -b feature/name-of-my-feature
*** make changes ***
git add file1 file2
git commit -m "my feature is done"
git push -u origin feature/name-of-my-feature
```

Then move to Github website and create a pull request for your branch.  You can always create a 'draft' pull request to generate a preview URL but also signal to a repository owner that it isn't completed.

## Local Development

For information on how to run the application locally to make changes, please see the [Local Development Page](https://github.com/uconndxlab/access2agriculture/wiki/Local-Development).
## Steps

1. Create an issue documenting the problem and any known causes.
2. Check out a branch referencing the issue number, like `iss-214`.
3. Make code changes.
4. Write a unit test based on the scenario that the produced the bug. Make sure it fails on `master` and passes on the issue branch.
5. Close the issue by referencing it in your commit message, e.g. `Closes #214`. More on that [here](https://help.github.com/articles/closing-issues-via-commit-messages/).
6. Create a pull request for someone to review your changes.
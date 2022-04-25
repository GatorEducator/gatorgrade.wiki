# GitHub Flow

The GitHub Flow of the project will work as follows.

`Main` - This branch will contain the combined work of all the groups. All features, bug fixes, and documentation will be branched off of this branch. All feature pull requests should merge into this branch.

## Branch Conventions

Branches will be named with the proper team prefix, followed by the type of branch it is, followed by a short descriptive name. The team prefix should be followed by a `/` and following words should be separated with a `-`.

### Team Prefixes

Generate -> `gen`

Input -> `in`

Output -> `out`

Integration -> `integ`

For example, a branch for the generate team that is adding a feature for generate a yaml file might use the following name:

`gen/feature-generate-yaml-file`

`Note:` this branch would merge into the main branch.

## Commit Messages

Please follow these guidelines when committing contributions:

* Commit messages should not exceed 50 characters (soft limit - exceptions include co-author or function names for example)
* Commit messages should be in imperative mood
* Should be void of all grammar and spelling mistakes
* Commits should be small and targeted.

## Pull Requests

When filling out the template, please fill out all the prompts. When it comes to test coverage please include the test coverage percentage provided by `pytest-cov` after running the test suite on the project with your changes. This is important because it helps us know how your additions affect the overall test coverage as well as the test coverage of your contributions.

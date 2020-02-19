## Coding Standards (Python)

Python code should follow the pyCodeStyle format and the pyLint linting rules

Spacing: 4 spaces per new line

## Best Practices

* Development should never be done against master; new branches should be created for each ticket 

* Multiple branches are allowed for a single ticket

* Branch name should contain the Issue ticket number as well as a brief description of the ticket: e.g. /BCKND-123_new_feature

* Pull requests require at least 1 approval by someone other than the authoring developer

* Pull requests with failing builds should not merged

* Unit tests should be written before a pull request is made that covers major portions of code that may fail.

## Git strategy is as follows: 
1. If you MUST push code that is partially complete then include "WIP" in the message of that commit.
2. Make the commit messages short but descriptive. (Not "I broke stuff" etc.)
3. Make PRs to the "pr" branch and include **every group member for review**, once one or more group members approve the request, then Joe will merge in the code and test it on the PR branch. After testing is complete the branch will be merged into master.
# Corrections or clarifications to point release

* Create branch 3.0.X
* Squashed pull request
* Merge edits into dev as appropriate

# Typos/Clarifications/Restructuring

* Commit message should start with `Typo`, `Clarifications`, `Restructuring`
* Commit directly to master


When making a new release of HAPI:

In the dev folder
1. make sure all the TOC links work in the dev spec document, especially if there were sections added in the middle that affect subsequent numbering
1. update the "Significant Changes to Specification" portion of the dev spec document to list all changes
1. also update the changelog.md to list the changes, with potentially more details than are put into the spec document
1. check out the project locally; create a new dir for the new release;
1. copy the dev version of the spec into the new directory and rename it with the right version tag
1. copy the dev version of the changelog (no need to rename)
1. commit and push the changes
1. update the hapi-server.org web page
1. update the README.md file for the project


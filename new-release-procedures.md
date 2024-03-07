# Corrections or clarifications to point release

* Create branch 3.X.Y
* Squashed pull request
* Merge edits into dev as appropriate

# Typos/Clarifications/Restructuring

* Commit message should start with `Typo`, `Clarifications`, `Restructuring`
* Commit directly to master

# New Release

First, make a new branch for the release prep.

In the dev folder
1. make sure all the TOC links work in the dev spec document, especially if there were sections added in the middle that affect subsequent numbering
1. make sure the JSON error codes in the appendix are consistent with the table earlier in the text
1. update all the version numbers of HAPI in the examples to the soon-to-be-latest version.
1. update the front matter with the right version info; if there are significant changes, those can be added to the front
1. check out the project locally; create a new dir for the new release;
1. copy the dev version of the spec into the new directory and rename it with the right version tag

The changelog can be updated first in the dev folder, and once all mods are done, then copy it to the new directory.

## Changelog
1. Put link to total diff since last release
1. Itemized list pointing to diffs that require schema updates (each pull request has the link of changes in the pull request)
1. Itemized list pointing to clarifications
1. Itemized list of non-backwards compatible changes
1. also update the changelog.md to list the changes, with potentially more details than are put into the spec document
1. copy the dev version of the changelog (no need to rename)
1. commit and push the changes
1. update the "Significant Changes to Specification" portion of the dev spec document to list all changes and point to location in changelog.md

## Update references to new release
1. update the [hapi-server.org web page](https://github.com/hapi-server/hapi-server.github.io)
1. update the [README.md file for the project](https://github.com/hapi-server/data-specification/blob/master/README.md)

# After release

Create a new branch, e.g., 3.2.0. Modify the dev README to have 3.2.0-dev in the header.
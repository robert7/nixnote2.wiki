## Intro
Development in this project uses a version of "[Git flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)" process.
Code gets created in so called "feature branches" (name convention: "feature/xyz"). Feature branches are not intended for public access. After particular feature or group is finished and passes basic testing, it gets merged into "**develop**" branch.

After some stabilization period/bug fixing etc. code from "[**develop**](https://github.com/robert7/nixnote2/tree/develop)" gets merged into "[**master**](https://github.com/robert7/nixnote2)" branch. Code in the "master" branch represents the latest "stable version".

## Development releases
So basically two branches "master" and "develop" are for "public access". After changes get merged in develop branch, [Travis CI](https://travis-ci.com/robert7/nixnote2) build is automatically triggered. Tip of the develop branch is marked by tag "continuous-develop". Resulting binary build in form of AppImage is published in [Releases](https://github.com/robert7/nixnote2/releases). In case you "follow the repository" you should get a notification. Mostly it happens rather quickly - like 15 minutes after code merge, the resulting build should be published.

Binary equivalent of the current develop branch are published as: [releases/tag/continuous-develop]( https://github.com/robert7/nixnote2/releases/tag/continuous-develop). That means if your [issue](https://github.com/robert7/nixnote2/issues) gets resolved, you can use this build to test the changes. Note that you can use the AppImage version even if you installed the Ubuntu version from the [NixNote PPA](https://github.com/robert7/nixnote2/wiki/NixNote-PPA). AppImage version and the PPA version of the same source version are equivalent. It is no problem to have "stable version from PPA installed" and download and try the latest development build. After you finished testing, you can either continue using the AppImage version or simply delete it. AppImage version of the build consist only of one file and if you run the file it doesn't install anything on your system.

Although I could easily create one, currently there is no "PPA version" of the "development version". I think this would only make things more complicated. It is easy to switch version of the AppImage on the same system (e.g. try new build then switch back to stable version), but its a bit more demanding to switch PPAs and installed Debian packages.

So it is no problem to have debian native package installed and run the AppImage version - both with use the same data and config without problem. Just don't run both at the same time (there is a protection against it: if you try to run two instances - the later one will activate the first one and quit).

## Stable releases
After stabilization period/bug fixing code from "develop" branch gets merged into "master" branch. Merge triggers [Travis CI](https://travis-ci.com/robert7/nixnote2) build and stable version of the AppImage should be published as [releases/tag/continuous]( https://github.com/robert7/nixnote2/releases/tag/continuous). Again it should happen in like 15 minutes after merge of the changes.

Normally after few hours Launchpad pickups the changes and the Ubuntu [NixNote PPA](https://github.com/robert7/nixnote2/wiki/NixNote-PPA) is updated. Latest version from PPA and latest "continuous" build should be ~equivalent.

## Tags
After some milestone is reached, tip of the "master" branch gets additional marker called "tag". Version numbering follows "[Semantic Versioning](https://semver.org/)". To follow the naming convention from the [upstream](https://github.com/baumgarr/nixnote2) there is additional prefix "v".

### Stable release tags
Tag example: "v2.1.0"

### Unstable release tags
Unstable releases have additional "suffix" after hyphen. 
Tag example: "v2.1.0-beta4"

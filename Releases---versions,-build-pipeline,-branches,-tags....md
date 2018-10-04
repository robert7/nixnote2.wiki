## Intro
Development in this project uses a version of "[Git flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)" process.
Code gets created in so called "feature branches" (name convention: "feature/xyz"). Feature branches are not intended for public access. After particular feature or group is finished and passes basic testing, it gets merged into "develop" branch.

After some stabilization period/bug fixing etc. code from "[develop](https://github.com/robert7/nixnote2/tree/develop)" gets merged into "[master](https://github.com/robert7/nixnote2)" branch. 

## Releases - binary builds
So basically two branches "master" and "develop" are for "public access". After changes get merged in develop branch, [Travis CI](https://travis-ci.com/robert7/nixnote2) build is automatically triggered. Tip of the develop branch is marked by tag "continuous-develop". Resulting binary build in form of AppImage is published in [Releases](https://github.com/robert7/nixnote2/releases). In case you "follow the repository" you should get a notification.

Binary equivalent of the current develop branch are published as: [releases/tag/continuous-develop]( https://github.com/robert7/nixnote2/releases/tag/continuous-develop). That means if your [issue](https://github.com/robert7/nixnote2/issues) gets resolved, you can use this build to test the changes. Note that you can use the AppImage version even if you installed the Ubuntu version from the [NixNote PPA](https://github.com/robert7/nixnote2/wiki/NixNote-PPA). AppImage version and the PPA version if the same source version are equivalent. It is no problem to have "stable version from PPA installed" and download and try the latest development build. After you finished testing, you can either continue using the AppImage version or just delete it. AppImage build consist only of one file and they don't install anything on your system.

Although I could easily create one, currently there is no "PPA version" of the "development version". I think this would only make things more complicated. It is easy to switch version of the AppImage on the same system (e.g. try new build then switch back to stable version), but its a bit more demanding to switch PPAs and installed Debian packages.

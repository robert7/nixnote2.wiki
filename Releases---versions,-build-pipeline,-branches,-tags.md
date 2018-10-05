## Intro
Development in this project uses a version of "[Git flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)" process.
Code gets created in "feature branches" (name convention: `feature/xyz`). Feature branches are not intended for public access. After particular feature or group is finished and passes basic testing, it gets merged into `develop` branch.

After some stabilization period/bug fixing etc. code from "[**develop**](https://github.com/robert7/nixnote2/tree/develop)" gets merged into "[**master**](https://github.com/robert7/nixnote2)" branch. Code in the `master` branch represents the latest "stable version".

Note: as of today (2018.09) there is no released "stable version" of v2.1 yet, but it is already very close. Stable enough for daily use.

## Development releases
So basically two branches "master" and "develop" are for "public access". After changes get merged in develop branch, [Travis CI](https://travis-ci.com/robert7/nixnote2) build is automatically triggered. Tip of the develop branch is marked by tag `continuous-develop`. Resulting binary build in form of AppImage is published in [Releases](https://github.com/robert7/nixnote2/releases). In case you "follow the repository" you should get a notification. Mostly it happens rather quickly - like in 15 minutes after code merge, the resulting build should be published.

Binary equivalents of the current `develop` branch are published as: [releases/tag/continuous-develop]( https://github.com/robert7/nixnote2/releases/tag/continuous-develop). That means if your [issue](https://github.com/robert7/nixnote2/issues) gets resolved, you can use this build to test the changes. Note that you can use the AppImage version even if you installed the Ubuntu version from the [NixNote PPA](https://github.com/robert7/nixnote2/wiki/NixNote-PPA). AppImage version and the PPA version of the same source version are ~equivalent. It is no problem to have "stable version from PPA installed" and download and try the latest AppImage version of development build. After you finished testing, you can either continue using the AppImage version or simply delete it. AppImage version of the build consist only of one file and if you run the file it doesn't install anything on your system.

Although I could easily create one, currently there is no "PPA version" of the "development version". So far I think, this would only make things more complicated. It is easy to switch versions of the AppImage on the same system (e.g. try new build, then switch back to stable version), but its a bit more demanding to switch PPAs and installed Debian packages. So better [keep it simple](https://en.wikipedia.org/wiki/KISS_principle)... :smile: 

So it is no problem to have debian native package installed and run the AppImage version - both with use the same data and config without problem. Just don't run both at the same time (there is a protection against it: if you try to run two NixNote instances - the later one will try to activate the first and quit).

## Stable releases
After stabilization period/bug fixing code from `develop` branch gets merged into `master` branch. Merge triggers [Travis CI](https://travis-ci.com/robert7/nixnote2) build and stable version of the AppImage should be published as [releases/tag/continuous](https://github.com/robert7/nixnote2/releases/tag/continuous). Again it should happen in like 15 minutes after merge of the changes.

Then normally after few hours [Launchpad](https://launchpad.net/~nixnote) pickups the changes and the Ubuntu [NixNote PPA](https://github.com/robert7/nixnote2/wiki/NixNote-PPA) is updated. Latest version from PPA and latest `continuous` build should be ~equivalent. After the PPA is updated, installed package on your Ubuntu system should automatically update (according how did you update settings). You can [force update](https://github.com/robert7/nixnote2/wiki/NixNote-PPA#manual-package-upgrade) if you want it immediately after it was published. 

## Tags
After some milestone is reached, tip of the "master" branch gets additional marker called "tag". Version numbering follows "[Semantic Versioning](https://semver.org/)". To follow the naming convention from the [upstream](https://github.com/baumgarr/nixnote2) in the created "git tags" there is additional prefix "v". 

### Stable release tags
Tag example: "v2.1.0"

According to semantic versioning - stable release numbers never contains hyphen.

Example of finding latest release:

```
$ git tag --list | grep '^v' | grep -v '-' | tail -n1
v2.0.2
```

### Unstable release tags
Unstable releases have additional "suffix" after hyphen. 
Tag example: "v2.1.0-beta4"

According to semantic versioning - unstable release numbers always contains hyphen.

Additionally the type of the release can be identified by containing the word "alpha" or "beta".

Example of finding latest non-alpha release:

```
$ git tag --list | grep '^v' | grep -v alpha | tail -n1
v2.1.0-beta3
```

### Untagged unstable releases
Because builds are published also between the "releases" - see continuous/continuous-develop builds, in order to make reporting bug easier, after each change there is additional alphabetical suffix. The version number then looks like "2.1.0-beta4c". 

"2.1.0-beta4c" is then a version somewhere between tags "v2.1.0-beta3" and "v2.1.0-beta4".

See also: [[HowTo - Check used application version]]
As alternative to [[AppImage version|HowTo - Run AppImage]] Ubuntu users can install native packages from NixNote PPA (https://launchpad.net/~nixnote) using:

```
sudo add-apt-repository ppa:nixnote/nixnote2-stable -y -u \
  && sudo apt install nixnote2 -y
```

For the PPA version the desktop icon should work out of the box and also it will be automatically updated (as its usual for other Ubuntu packages).

Currently automatic updates and [[theme-ing|NixNote Themes]] only work with native packages.

For more details (history/etc) see [issue #6](https://github.com/robert7/nixnote2/issues/6)..
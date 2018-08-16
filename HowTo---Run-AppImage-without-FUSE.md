[Filesystem in Userspace (FUSE)](https://en.wikipedia.org/wiki/Filesystem_in_Userspace) is a system that lets non-root users mount filesystems.
Many distributions have a working FUSE setup out-of-the-box. However if it is not working for you, you may need to install and configure FUSE manually ...or you may want to unpack AppImage and run extracted version.

See also: [How to install FUSE](https://github.com/AppImage/AppImageKit/wiki/FUSE)

Here short intro how you can run AppImage if you don't have FUSE installed (and for what ever reason you don't want to install).

[[images/arch-linux1.png]]

[[images/arch-linux2.png]]

./NixNote2.AppImage --appimage-extract

[[images/arch-linux3.png]]

[[images/arch-linux4.png]]

[[images/arch-linux5.png]]


## TL;DR
* For Ubuntu users its recommended to install from [NixNote PPA](https://github.com/robert7/nixnote2#ubuntu) (but of course the AppImage will also work)
* [Download AppImage file](https://github.com/robert7/nixnote2/releases) - e.g. [stable build - NixNote2-x86_64.AppImage](https://github.com/robert7/nixnote2/releases/download/continuous/NixNote2-x86_64.AppImage)
* Mark as executable
  * e.g. in file manager  
  * or from command line by executing `chmod a+x NixNote*.AppImage`
* See intro on [appimage.org](https://appimage.org/) - https://youtu.be/nzZ6Ikc7juw
* Optional: rename & move to some directory on your [$PATH](https://stackoverflow.com/questions/14637979/how-to-permanently-set-path-on-linux-unix) 
* Optional: create desktop icon  ... or you can even put in in $HOME/Desktop
* In case you want to "uninstall" ... just delete the downloaded "AppImage" file
* in case it doesn't work read further bellow - or check [[FAQ]]


## Mark as executable
### Example - using file manager
[[images/arch-linux1.png]]

[[images/ubuntu-appimage1.png]]

### Example - chmod
[[images/app-image1.png]]

## Run
Simple as: `./NixNote-2.1.0-x86_64.AppImage` (or just double click on it in file manager :) )
[[images/app-image2a.png]]

[[images/app-image2.png]]

## Rename & move
Optional step: move somewhere you like it. You may remove the "AppImage" extension or let it there - its up to you. Has no influence on the app.

Command line: `mv NixNote-2.1.0-x86_64.AppImage $HOME/bin/nixnote2`

[[images/app-image3.png]]

## Desktop icon
Optional step: create desktop icon. Note following part is for Ubuntu, but should be similar for other linux distributions (there should be plenty howto's online..).

Create/open file $HOME/Desktop/NixNote2.desktop in your text editor (e.g. [gedit](https://wiki.gnome.org/Apps/Gedit)).
Suggested content: 

```[Desktop Entry]
Name=NixNote v2.1
Comment=NixNote v2.1
Exec=/opt/bin/nixnote2
Icon=/opt/bin/nixnote2.png
Terminal=false
Type=Application
Categories=Network
Name[en_US]=NixNote2
Comment[en_US.UTF-8]=NixNote2
```
* Download [nixnote2.png - icon file](https://github.com/robert7/nixnote2/blob/master/images/nixnote2.png) and save it in the same directory as you put the AppImage binary.
* Change `/opt/bin/` in the example, to the real path where you did put the binary and icon

[[images/app-image4.png]]

[[images/app-image5.png]]


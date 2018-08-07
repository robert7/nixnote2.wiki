* For the list of all changes see [CHANGELOG](/robert7/nixnote2/blob/master/docs/CHANGELOG.md)
* If you currently use v2.0, be sure to read [[Migration-v2.0-to-v2.1]]
* Look in [[FAQ / HowTo|FAQ]] wiki section for info how to run the AppImage
* [Binaries](https://github.com/robert7/nixnote2/releases)

### Know limitations/bugs
* For some reason new notes often fall into "Conflict" notebook and can't be synced. But there is easy workaround, simply drag the note back to original notebook and it will sync. This will be fixed in beta-2. 
* Currently there is only one fixed sorting: by relevance and last update date - later more ordering options will be added
* Themeing support works, but currently is rudimentary. Icons are sub optimal in dark mode.
* Logging and statusbar updates improved, but not yet satisfactory.
* Translation files are not yet updated (so some messages may show in english only)
* Encrypted notes are currently not supported

***

* v2.1.0-aplha-10 (should be already quite OK from version "beta-1")
  * The "Simplify formatting" function is experimental - may work on some use cases and not for others - currently discards images - use only where appropriate
  * HTML cleanup/ENML conversion is refactored and may not yet be fully stable
  * medias in notes don't work except for images
This basically worked in v.2.0 but I did minor fixes in "`--show`" option, which prevented it from correct working in some specific circumstances - like if the NixNote was already open but only e.g. hidden by other window

Exact way how to do it depends on the window manager present in your linux distribution (but there should be plenty of howto's online for your flavor). Following tutorial is for Gnome desktop which is default in Ubuntu 18.04 Bionic.


How to do it:
* Open System Settings and find Keyboard or Keyboard/Shortcuts/Custom shortcuts (in Ubuntu 16.04 Unity window manager)
* There should be "+" button somewhere - click on it
* Add required action and select shortcut which is appropriate for you (e.g. in my case I used `Super+N` and `Control+Super+N`)
* Available nixnote signal command (see `nixnote21 --help` for full list). Adapt binary path according where did you install nixnote.
  * `/opt/bin/nixnote21 signalGui --show`
  * `/opt/bin/nixnote21 signalGui --newNote`


[[images/nixnote-global-keyboard-shortcuts-1.png]]

[[images/nixnote-global-keyboard-shortcuts-2.png]]

[[images/nixnote-global-keyboard-shortcuts-3.png]]













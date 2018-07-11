This is for users of NixNote v2.0 who want to try v2.1
* Both versions should coexist without problem while using the same directory (there has been small changes
  in data structure, but those are compatible in both ways). So you can try beta version of v2.1 and then
  switch back to v2.0.
* v2.1 stores data per default in standard directories for given distribution
  * default config directory: $HOME/.config/nixnote2
  * default data directory: $HOME/.local/share/nixnote2
  * v2.0 stored both config and data in $HOME/.nixnote - if this directory exists, it will be also used for v2.1
* Config file has same structure

Also look at [[Release notes v2.1]]
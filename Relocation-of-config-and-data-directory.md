### TL;DR
To run NixNote from user specified directory: `nixnote21 --configDir=/any/directory/you-want` 

### Legacy
Config and data directory in v2.0 was fixed to `$HOME/.nixnote`.

### Migration
To make migration easier and e.g. testing of v.2.0 together with v2.1 on the same data, if the v.2.1 detects that $HOME/.nixnote exists, it will be used. This will make v2.1 to pickup the "legacy" data and work with it correctly. The used data and config format is compatible in both ways. So you can start v2.1 on data from v2.0 and then switch back to v2.0. Just in this case **never run both versions at the same time** (there is a locking it place, this shouldn't make this possible, but but better don't event try :) )

In case `$HOME/.nixnote` doesn't exist, v2.1 will create config in `$HOME/.config/nixnote2` and data in `$HOME/.local/share/nixnote2`.

### Manual override
You can manually override this by using command line `--configDir`.

Example: `nixnote21 --configDir=$HOME/.nixnote21` would instruct Nixnote to store both config and data  in `$HOME/.nixnote21`. So you can e.g. start NixNote from a thumbdrive.

### Sandboxing
If you want e.g. sandbox the new version to be sure it completely separated from existing v2.0 - you could do: `cp -rf $HOME/.nixnote $HOME/.nixnote21` and then start `nixnote21 --configDir=$HOME/.nixnote21`.

### Encrypted data directory
Another variant: let say you want encrypted data storage.
Mount encrypted volume e.g. with truecrypt to `/media/truecrypt1`, then `nixnote21 --configDir=/media/truecrypt1/nixnote21`.

Note: there is additional option `--dataDir` so you can override "config dir" with one value and "data dir" with another, but in most cases this would be overkill. If `--configDir` is used and `--dataDir` is not used then `dataDir` will default to `configDir`.


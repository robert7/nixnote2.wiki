If you want to [[create issue|HowTo - create-issue]] on github - you may also want post log contents.

First [[find out where your log file is|HowTo - Check-contents-of-log-file]] and optionally [[adjust log level|HowTo - Change-logging-level]].

Then you may want to compress the whole log directory to a zip file:

[[images/log-file-06.png]]

Adjust zip file name:

[[images/log-file-07.png]]

Then drag it to the issue text.

[[images/log-file-08.png]]

[[images/log-file-10.png]]

```diff
- - - WARNING: Make sure no private data is included, before posting to github. See below.. - - - 
```

If you use [[DEBUG log level or higher|HowTo - Change-logging-level]], then subdirectory `files` **contains full text of notes. If note content is not relevant to the issue, just delete content of the "files" subdirectory**.


Log file only contains one application session - its always deleted when the app starts. Make sure you reproduced the issue in the session, you taking the log files from.
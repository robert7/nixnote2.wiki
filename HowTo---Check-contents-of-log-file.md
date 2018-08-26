If you want to analyse some problematic behavior, you may want to examine contents of the log file.

First find out where the log file is on your file system by opening menu "Help/Data and log location info". If you are into command line, open terminal, navigate to the file and use e.g. [less](https://en.wikipedia.org/wiki/Less_(Unix)) to open it.

Log location info (example):

[[images/application-files-info-01.png]]

Display file content with `less` (example):

[[images/log-file-01.png]]

[[images/log-file-02.png]]

Or you may want to some gui tool - e.g. [glogg](https://glogg.bonnefon.org/).

[[images/log-file-03.png]]

You may open the log file from your file browser:

[[images/log-file-04.png]]

Note that if log levels is at least DEBUG, then there are additional details in the "files" subdirectory. Those may contain full note contents.

If you want to add log file to [[github issue|HowTo - create-issue]] - proceed to: [[add log file|HowTo - Add-log-file-to-the-github-issue]].




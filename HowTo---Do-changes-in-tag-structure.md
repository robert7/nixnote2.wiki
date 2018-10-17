## Recommendations

* If possible ... avoid :)

## Steps 
* Do plan it a bit ahead, group required changes and do it e.g. one time in X months
* Don't do it in nixnote
* Use Evernote web client or better official [Evernote Windows client](https://evernote.com/download) (e.g. via [Virtualbox](https://www.virtualbox.org/wiki/Downloads))
* Do sync all changes to cloud, verify its correct and final (e.g. with web client in case you did the tag cleaup in Windows client)
* Sync the changes down to NixNote
  * Note in case you change many notes, e.g. you reassign tags to 500 notes or more, you almost sure hit the "[rate limit](https://dev.evernote.com/doc/articles/rate_limits.php)" .. because the limit is per hour and you may need "few limit chunks" - the sync may take few hours. Messages is like "**RateLimitExceeded**[19]: **API rate limit exceeded**. Application will continue to sync in XY minutes"
  * In case the sync doesn't work - you may delete [nixnote data directory](https://github.com/robert7/nixnote2/wiki/Relocation-of-config-and-data-directory) and do a [full initial sync](https://github.com/robert7/nixnote2/wiki/Getting-started#login-and-initial-sync)
* And maybe a backup before, isn't that bad idea
* And as it is quite lot of work, don't repeat it often :)

Note: I think at the time you'll have many notes, spending too much time tagging the content isn't worth the spent effort. But your view/use case may be different, so "your mileage may vary" :)

I simply try to put the words, I expect to use at the time of search, in the note title. For my it works quite well. I do tag a bit to use tags as a hint for [relevance evaluation](https://github.com/robert7/nixnote2/wiki/New-features-in-v2.1).

See also:
* [issue #10 - more info and discussion](https://github.com/robert7/nixnote2/issues/10).
* [issue #42 - how to fix tags out of sync](https://github.com/robert7/nixnote2/issues/48)

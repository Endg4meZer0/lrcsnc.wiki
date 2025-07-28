Here lies the table of compatibility with different players.

|Player|Works?|Comment|
|------|------|-------|
|Spotify|**Yes (but)**|Spotify has an internal bug that if you leave it on auto-play, all the next tracks will suffer from about a 3-5s offset in actual position. This bug affects even the Spotify's internal lyrics window (the one with Musixmatch). Of course, MPRIS is not an exception, so if you leave Spotify on auto-play, lrcsnc will get de-synced on the next song. The only ways to fix the de-synchronization is to seek on the progress bar, to hit pause and then play again, or to explicitly skip to the next song before it goes into auto-play.|
|cmus|**Yes**|If you experience visible lyric jumps on seeks, try building cmus with [#1408](https://github.com/cmus/cmus/pull/1408)|
|mpd|**Yes (but)**|See [MPRIS support for MPD](https://wiki.archlinux.org/title/Music_Player_Daemon/Tips_and_tricks#MPRIS_support). It's better to use mpDris2, since mpd-mpris can not send Seeked signals. I've also experienced an issue that lyrics appear too early - the easiest workaround is to set `timestamp-offset` to about 0.75 in lrcsnc's configuration (the value may differ; 0.75 was perfect for my example).|
|kew|**Yes**||
|musikcube|**Yes**||
|audacious|**Yes**||

If you want to get additional information on a player not listed in here, start a discussion.

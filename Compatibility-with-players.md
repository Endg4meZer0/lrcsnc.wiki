lrcsnc's requirements for player's MPRIS implementation are as follows:
* Player must follow the specification when it comes to size and accuracy of data (e.g., position should be in microseconds).
* Player must send data like playback status, position and identity.
* Player must send following tags in metadata:
  * `xesam:title`
  * `xesam:artist`
  * `xesam:album`
  * `mpris:length`
  * It is also preferable that player sends `xesam:albumArtist` for better work of lrcsnc's best lyrics data picker algorithm.
* Player should send Seeked signals properly for the lrcsnc's synchronization technique to work best.

Here lies the table of compatibility with different players.

|Player|Works?|Comment|
|------|------|-------|
|Spotify|**Yes (but)**|Spotify has an internal bug that if you leave it on auto-play, all the next tracks will suffer from about a 3-5s offset in actual position. This bug affects even the Spotify's internal lyrics window (the one with Musixmatch). Of course, MPRIS is not an exception, so if you leave Spotify on auto-play, lrcsnc will get de-synced on the next song. The only ways to fix the de-synchronization is to seek on the progress bar, to hit pause and then play again, or to explicitly skip to the next song before it goes into auto-play.|
|cmus|**Yes**|If you experience visible lyric jumps on seeks and want to get rid of them, try building cmus with [#1408](https://github.com/cmus/cmus/pull/1408)|
|fooyin|**Yes (but)**|Fooyin has a thing that it desyncs just a bit (no more than 500ms) if you seek the song using progress bar. Bear that in mind.|
|mpd|**Yes (but)**|See [MPRIS support for MPD](https://wiki.archlinux.org/title/Music_Player_Daemon/Tips_and_tricks#MPRIS_support). It's better to use mpDris2, since mpd-mpris can not send Seeked signals. I've also experienced an issue that lyrics appear too early - the easiest workaround is to set timing's offset to about 0.75 in lrcsnc's configuration (the value may differ; 0.75 was perfect for my example).|
|kew|**Yes**||
|musikcube|**Yes**||
|audacious|**Yes**||

If you want to get additional information on a player not listed in here, start a discussion.

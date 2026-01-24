lrcsnc's requirements for player's MPRIS implementation are as follows:
* Player must follow the specification when it comes to data types (e.g., position should be sent in microseconds). 
* Player must send data like playback status, position and identity.
* It is preferable for the sent position to be precise down to milliseconds, but lrcsnc will work well with precision down to seconds too.
* Player must send following tags in metadata:
  * `xesam:title`
  * `xesam:artist`
  * `xesam:album`
  * `mpris:length`
  * It is also preferable that player sends `xesam:albumArtist` for better work of lrcsnc's best lyrics data picker algorithm.
* Player must send Seeked signals properly for the lrcsnc's synchronization to work best.

Here lies the table of compatibility with different players.

|Player|Works?|Comment|
|------|------|-------|
|Spotify|**Yes (but)**|Spotify has an internal bug that if you leave it on auto-play, all the next tracks will suffer from about a 3-5s offset in actual position. This bug affects even the Spotify's internal lyrics window. Of course, MPRIS is not an exception, so if you leave Spotify on auto-play, lrcsnc will get visibly de-synced on the next song. The only ways to fix the de-synchronization is to seek on the progress bar, to hit pause and then play again, or to explicitly skip to the next song before it goes into auto-play.|
|cmus|**Yes**|If you experience visible lyric jumps on seeks and want to get rid of them, try building cmus with [#1408](https://github.com/cmus/cmus/pull/1408)|
|Fooyin|**Yes (but)**|Seeking using progress bar can de-sync the Fooyin's internal position meter in a following way: seeking will set an internal position with precision down to milliseconds, but the actual audio stream will only seek to a position with precision down to seconds. That affects the lyrics perception, but usually with not more than 1 second of difference.<br>**TL;DR** when you seek using progress bar, it may de-sync.|
|mpd|**Yes (but)**|See [MPRIS support for MPD](https://wiki.archlinux.org/title/Music_Player_Daemon/Tips_and_tricks#MPRIS_support). It's better to use mpDris2, since mpd-mpris can not send Seeked signals. I've also experienced an issue that lyrics appear too early - the easiest workaround is to set timing's offset to about 0.75 in lrcsnc's configuration (the value may differ; 0.75 was perfect for my example).|
|kew|**Yes**||
|musikcube|**Yes**||
|audacious|**Yes**||

If you want to get additional information on a player not listed in here, start a discussion.

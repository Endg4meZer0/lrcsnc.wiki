> # NOTE: The configuration may often change in v0.x versions.

Configuration is read from several places:
1. User config directory (`$HOME/.config/lrcsnc/config.toml`)
2. System config directory (`/etc/lrcsnc/config.toml`)
3. The default one (embedded into binary)

You can get a fresh copy of a default config by using `lrcsnc --config-gen <path>`.

You can also specify your own configuration file to use with `lrcsnc -c <path>`.

***

# Default configuration

As of v0.1.0, the default configuration file looks like that:

```toml

[player]
included-players = ["cmus", "spotify"]
excluded-players = []

[lyrics]
provider = "lrclib"
timestamp-offset = 0.0

[lyrics.romanization]
japanese = true
chinese = true
korean = true

[cache]
enabled = true
dir = "$HOME/.cache/lrcsnc"
life-span = 168
store-condition = 100

[output]
type = "piped"

[output.piped]
destination = "stdout"
json = "none"
insert-newline = true

[output.piped.json-waybar]
alt = ""
tooltip = "{artists} - {title} - {album}"
class = "{playback-status} {lyrics-status}"

[output.piped.text]
format = "{icon} {lyric} {multiplier}"

[output.piped.multiplier]
format = "(x{value})"

[output.piped.lyric]
icon = "♫"

[output.piped.not-playing]
text = " Nothing is playing"

[output.piped.song-not-found]
enabled = true
icon = "⨯"
text = "Song not found!"

[output.piped.no-synced-lyrics]
enabled = true
icon = "󰦨"
text = "Lyrics are not synced!"

[output.piped.loading-lyrics]
enabled = true
icon = "󱥸"
text = "Loading..."

[output.piped.error-message]
enabled = true
icon = ""
text = "An error occured! Check logs for info!"

[output.piped.instrumental]
interval = 0.66
symbol = "♪"
max-symbols = 3

```

***

# The purpose of everything

## `[player]`
This section configures settings regarding what player to listen for.

`included-players` - an array of names that lrcsnc will try to match MPRIS clients by and *only* listen to them. It can be just a part of a name (e.g. "cmus", "mus" or "yer2.cmus" will all match for "org.mpris.MediaPlayer2.cmus"). Currently it does not guarantee that the first fitting name in the array will be picked if two or more included players are available. Mutually exclusive with `excluded-players` (if they are both set, `included-players` takes precedence).

`excluded-players` - an array of names that lrcsnc will try to match MPRIS clients by and *never* listen to them. It can be just a part of a name (e.g. "firefox" for all the various "org.mpris.MediaPlayer2.firefox-*whatever*"). Mutually exclusive with `included-players` (if they are both set, `excluded-players` is ignored in favor of `included-players`).

## `[lyrics]`
This section configures stuff about lyrics as where to get the from and what to do with them afterwards.

`provider` - the name of lyrics provider to use. Currently the only valid value is "lrclib" as it is the only provider lrcsnc as of v0.1.0 supports. The underlying system for picking a provider may change in the future with the addition of new providers.

`timestamp-offset` - an offset for every lyric in seconds. Can be negative. For example, set to about `0.3` for better experience on Bluetooth headphones.

### `[lyrics.romanization]`
The subsection of `[lyrics]` that configures romanization of other languages.

`japanese` - boolean for turning on and off the Japanese romanization. Requires `kakasi` dependency to work.

`korean` - boolean for turning on and off the Korean romanization.

`chinese` - boolean for turning on and off the Chinese romanization.

## `[cache]`
This section configures some details of the cache system in lrcsnc.

`enabled` - boolean for turning on and off the cache system in its entirety.

`dir` - path to a directory where cache will be stored.

`life-span` - time (in hours) for how long cache is considered fresh. Can *not* be negative. Set to `0` for infinite life-span (not recommended).

`store-condition` - a bit set that states the conditions for cache to be stored. The first bit is "to store cache if the lyrics are synced", the second - "to store cache if the lyrics are plain (present, but not synced)", the third - "to store cache if the song is instrumental".

## `[output]`
This section configures how lrcsnc outputs information.

`type` - the chosen output type. As of v0.1.0, lrcsnc only has "piped" output type.

### `[output.piped]`
The subsection of `[output]` for "piped"-specific settings.

`destination` - either "stdout" or a path to a file where the output will be piped to.

`json` - what kind of output will lrcsnc provide: "none" for plain text, "generic" for generic JSON, "waybar" for waybar's [specific](https://github.com/Alexays/Waybar/wiki/Module:-Custom#return-type) JSON for custom widgets.

Generic JSON looks like this:
```json

{"text": "some lyric", "title": "song title", "artist": "all artists joined by ', '", "album": "some album", "player": "player identity like 'cmus' or 'Spotify'", "position": "01:32", "duration": "03:45"}

```
Position is *not* updated each second; you should not use it as a means of getting **precise** position.

`insert-newline` - boolean for inserting a new-line character after each output line. Should be toggled on for "stdout" and waybar, may be toggled off for piping into a file since it always replaces the old content of the file each time output prints anyway.

### `[output.piped.json-waybar]`
A subsection for some detailed settings of waybar's JSON output type.

`alt` - sets the "alt" parameter in waybar's JSON.

`tooltip` - sets the "tooltip" parameter in waybar's JSON.

Available placeholders for `alt` and `tooltip`:
- `{text}` - the displayed text
- `{title}` - song title
- `{artist}` - the first artist
- `{artists}` - all the artists joined by `, `
- `{album}` - song's album
- `{position}` - player's position formatted as "01:23" (same warning as in generic JSON)
- `{duration}` - song's duration formatted as "01:23"

`class` - sets the "class" parameter in waybar's JSON.

Available placeholders for `class`:
- `{playback-status}` - is replaced by "playing", "paused" or "stopped" depending on the current player's playback status.
- `{lyrics-status}` - is replaced by "synced", "plain", "instrumental", "not-found", "loading" or "unknown" depending on the current song's lyrics status.

### `[output.piped.text]`
A subsection for formatting the displayed text.

`format` - how lrcsnc's output should look in the end. All the extra spaces are trimmed before output.

Available placeholders:
- `{icon}` - replaced by a corresponding icon depending on lyrics status.
- `{lyric}` - replaced by either an actual lyric or a message depending on the lyrics status.
- `{multiplier}` - replaced by lyric's multiplier (how many times did the lyric repeat).

### `[output.piped.multiplier]`
A subsection for formatting the multiplier in the displayed output.

`format` - how multiplier should look like. Can be empty for no multiplier at all.

Available placeholders:
- `{value}` - replaced by times the lyric repeated.

### `[output.piped.lyric]`
A subsection for customizing a situation when the output is a true lyric.

`icon` - what icon should generic lyrics use. Can be empty for no icon.

### `[output.piped.not-playing]`
A subsection for customizing a situation when nothing is playing (the playback is **stopped**).

`text` - a full on placeholder text that will replace the usual output format.

### `[output.piped.song-not-found]`
A subsection for customizing a situation when lyrics were not found at all.

`enabled` - boolean for whether to enable this specific customization.

`icon` - self-explanatory.

`text` - self-explanatory.

### `[output.piped.no-synced-lyrics]`
A subsection for customizing a situation when lyrics are found, but they're not synced.

`enabled` - boolean for whether to enable this specific customization.

`icon` - self-explanatory.

`text` - self-explanatory.

### `[output.piped.loading-lyrics]`
A subsection for customizing a situation when lyrics are still loading in.

`enabled` - boolean for whether to enable this specific customization.

`icon` - self-explanatory.

`text` - self-explanatory.

### `[output.piped.error-message]`
A subsection for customizing a situation when there is some kind of error encountered.

`enabled` - boolean for whether to enable this specific customization.

`icon` - self-explanatory.

`text` - self-explanatory.

### `[output.piped.instrumental]`
A subsection for customizing the output when lyric is empty (either because song is instrumental, or it is an instrumental part, or there is situation as described in several configs above).

`interval` - interval in seconds of how much time should pass before another instrumental tick. Can not be less than 0.1.

`symbol` - what string is used as an instrumental tick. Set to empty string to effectively disable instrumental ticks (but it'd be better if you do it by modifying the next parameter).

`max-symbols` - the maximum amount of such strings. Set to 0 to disable instrumental ticks.
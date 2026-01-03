> [!NOTE]
> The configuration may often change in v0.x versions. Be sure to check this page after an update if something doesn't work anymore.

Configuration is read from several places:
1. User config directory (`$HOME/.config/lrcsnc/config.toml`)
2. System config directory (`/etc/lrcsnc/config.toml`)
3. The default one (embedded into binary)

You can get a fresh copy of a default config by using `lrcsnc --config-gen <path>`.

You can also specify your own configuration file to use with `lrcsnc -c <path>`.

***

# Default configuration

As of v0.1.2, the default configuration file looks like that:

```toml

[player]
included-players = []
excluded-players = ["firefox", "zen"]

[net]
is-server = false
protocol = ""
listen-at = ""

[lyrics]
provider = "lrclib"
timing-offset = 0.0

[lyrics.romanization]
korean = false
chinese = false

[cache]
enabled = true
dir = "$HOME/.cache/lrcsnc"
life-span = 720

[cache.store-condition]
if-synced = true
if-plain = false
if-instrumental = true

[client]
destination = "stdout"
template = "%text%"
insert-newline = true

[client.format]
lyric = "%lyric%%multiplier%"
multiplier = " (x%value%)"
not-playing = " Nothing is playing"
no-lyrics = "⨯ No lyrics!"
no-synced-lyrics = "󰦨 No synced lyrics!"
loading-lyrics = "󱥸 Loading..."
error-message = " An error occured! Check logs for info!"

[client.format.instrumental]
interval = 0.66
symbol = "󰎇"
max-symbols = 3

```

***

# The purpose of everything

## `[player]`
This section configures settings regarding what player to listen for.

`included-players` - an array of names that lrcsnc will try to match MPRIS clients by and *only* listen to them. It can be just a part of a name (e.g. "cmus", "mus" or "yer2.cmus" will all match for "org.mpris.MediaPlayer2.cmus"). Currently it does not guarantee that the first fitting name in the array will be picked if two or more included players are available due to the nature of priorities in MPRIS. Mutually exclusive with `excluded-players` (if they are both set, `included-players` takes precedence).

`excluded-players` - an array of names that lrcsnc will try to match MPRIS clients by and *never* listen to them. It can be just a part of a name (e.g. "firefox" to prevent all the various "org.mpris.MediaPlayer2.firefox-*whatever*" from ever being used by lrcsnc). Mutually exclusive with `included-players` (if they are both set, `excluded-players` is ignored in favor of `included-players`).

## `[net]`
This section configures connection side of lrcsnc: it allows a certain set of parameters like listen path to be integrated into specific configuration file for faster access instead of using `-l <path>` and etc. all the time. If you do not wish to use the client-server architecture, you may never look at this section at all.

`is-server` - a boolean that specifies, should lrcsnc that uses this configuration file be launched as server. If true, the following parameters must be set as well. if false, lrcsnc is expected to launch either in stand-alone mode (if the following parameters are also empty) or as client (if not empty).

`protocol` - the name of protocol to use. Should be either `unix` for UNIX sockets or `tcp` for a net connection.

`listen-at` - the path where the connection takes place. If protocol is `unix`, it should be a valid UNIX file path (e. g. `/tmp/lrcsnc.sock`). If protocol is `tcp`, it should be a string of `<ip>:<port>` format (e.g. `127.0.0.1:12415`).

## `[lyrics]`
This section configures stuff about lyrics as where to get the from and what to do with them afterwards.

`provider` - the name of lyrics provider to use. Currently the only valid value is "lrclib" as it is the only provider lrcsnc as of v0.1.2 supports. The underlying system for picking a provider may change in the future with the addition of new providers.

`timestamp-offset` - an offset for every lyric in seconds. Can be negative. For example, set to about `0.3` for better experience on older Bluetooth headphones.

### `[lyrics.romanization]`
The subsection of `[lyrics]` that configures romanization of other languages.

`korean` - boolean for turning on and off the Korean romanization.

`chinese` - boolean for turning on and off the Chinese romanization.

## `[cache]`
This section configures some details of the cache system in lrcsnc.

`enabled` - boolean for turning on and off the cache system in its entirety.

`dir` - path to a directory where cache will be stored. All the environmental variables are expanded.

`life-span` - time (in hours) for how long cache is considered fresh. Can *not* be negative. Set to `0` for infinite life-span (not really recommended, the default value should provide good enough balance between net usage and freshness of data).

### `[cache.store-condition]`
This subsection configures conditions when the lyrics data should be cached.

`is-synced` - a boolean that marks if the lyrics data should be cached when it has synced lyrics.

`is-plain` - a boolean that marks if the lyrics data should be cached when it has plain lyrics (not recommended due to possibility of having lyrics updated on provider but availability of cached data blocking these updates until the life span of cached data runs out).

`is-instrumental` - a boolean that marks if the lyrics data should be cached when it has an instrumental mark.

## `[client]`
This section configures how lrcsnc outputs information when in client/stand-alone mode.

`destination` - either "stdout" or a path to a file where the output will be piped to.

`template` - a TOML string that specifies the template of output. 

Supports the following tags:
* `%text%` - the text that should be showed at the moment; can be either a lyric, an instrumental output, or an error message (they're actually displayed together with instrumental output, but that's not the point).
* `%artist%` - the currently playing song's (first) artist
* `%artists%` - the currently playing song's artists (if there are more than one, the list is concatenated by `, `)
* `%album%` - the currently playing song's album
* `%position%` - the currently playing song's position in `MM:SS` format (not recommended to use 'cause it doesn't really work as it is only updated every time the lyric changes)
* `%duration%` - the currently playing song's duration (length) in `MM:SS` format
* `%rate%` - the current player's playback rate in `X.XXx` format (the `x` is actual `x`, not a number)
* `%playback-status%` - the current player's playback status. Can be either `playing`, `paused` or `stopped`
* `%lyrics-status%` - the currently playing song's lyrics data status. Can be `synced`, `plain`, `instrumental` (as in "has instrumental mark"), `not-found`, `loading` and `unknown`
* `%player-name%` - the current player's name

Examples:
* The simplest example is in the default configuration: `template = "%text%"` basically is just the raw output of the current lyric (or message).
* Another example is making a JSON template. It is possible to use TOML's functionality of multi-line strings (`"""string"""`, [see more](https://toml.io/en/v1.1.0#string)) to make a JSON structure like this:
```toml

template = """{
    "t": "%text%",
    "ps": "%playback-status%",
    "ls": "%lyrics-status%",
    "pn": "%player-name%",
}"""

```

`insert-newline` - a boolean for inserting a new-line character after each output line. Should be toggled on for "stdout" and most other cases, but may be preferable to have it toggled off for piping into a file.

### `[client.format]`
This subsection is used for customizing the output of lyrics and other messages.

`lyric` - a template for lyric output.

Supports following tags:
* `%lyric%` - the lyric itself
* `%multiplier%` - the multiplier (how many times that lyric has been showed repeatedly up to that moment)

`multiplier` - a template for multiplier. Is only shown when multiplier value is greater than 1.

Supports following tags:
* `%value%` - the multiplier value (as in `2`, `3` and so on).

Example: ` (x%value%)` in default configuration stands for ` (x2)` (2 is taken as example, it can be any number) at the end of the lyric that has repeated itself (so basically got showed a **second** (again, in this example) time). The extra space at the beginning divides the lyric and multiplier when they're actually applied during formatting the `%lyric%%multiplier%` template of the default configuration without adding an extra space directly in the lyric template.

`not-playing` - a template for the message when nothing is playing. Supports no tags.
`no-lyrics` - a template for the message when lyrics were not found. Supports no tags.
`no-synced-lyrics` - a template for the message when only synced lyrics were not found (but plain lyrics were). Supports no tags.
`loading-lyrics` - a template for the message when the lyrics are loading. Supports no tags.
`error-message` - a template for the message when an error has occurred. Supports no tags.

### `[client.format.instrumental]`
This subsection customizes the output when lyric is empty (either because song is instrumental, or it is an instrumental part between lyrics, or the message is displayed).

`interval` - interval in seconds of how much time should pass before another instrumental tick. Can not be less than 0.1.

`symbol` - what string is used as an instrumental tick. Set to empty string to effectively disable instrumental ticks (but it'd be better if you do it by modifying the next parameter).

`max-symbols` - the maximum amount of such strings. Set to 0 to disable instrumental ticks.
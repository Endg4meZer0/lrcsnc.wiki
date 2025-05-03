## Usage in Waybar
`config.json`

```json

...
    "custom/lrcsnc": {
        "exec": "/home/endg4me/Coding/from-pc/lrcsnc/lrcsnc",
        "return-type": "json",
        "hide-empty-text": true,
        "max-length": 100,
        "tooltip": true,
        "escape": true,
        "on-click": "playerctl play-pause",
        "on-click-right": "playerctl next",
        "on-click-middle": "playerctl previous"
    },
...

```

`style.css`

```css

...
  #custom-lrcsnc {
    color: #17191e;
    padding-left: 16px;
    padding-right: 16px;
    background-color: #8bf6d4;
    border-radius: 16px;

    transition: all 0.5s ease;
  }

  #custom-lrcsnc.plain {
    background-color: #f6eb8b;
  }

  #custom-lrcsnc.paused {
    background-color: #f6c18b;
  }

  #custom-lrcsnc.stopped {
    background-color: #f68b8b;
  }

  #custom-lrcsnc.not-found {
    background-color: #f68b8b;
  }

  #custom-lrcsnc.instrumental {
    background-color: #8be6f6;
  }

  #custom-lrcsnc.loading {
    background-color: #8bf68d;
  }
...

```
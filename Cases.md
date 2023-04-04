Name in config: `cases`

This plugin contains basic configuration for cases created by other plugins

## Configuration options
| Option | Description | Type | Default |
|--------|-------------|------|---------|
| log_automatic_actions | Note from streetcar team: We don't know what this does, just set it as `true` | boolean | true |
| case_log_channel | Where to log new cases | string | null |
| show_relative_time | If you want to show a relative time on the `!cases` command. | boolean | true |
| relative_time_cutoff | The amount of time after which `!cases` will show the full date, not a relative time (e.g. "5 hours ago") | delay | 7d |
| case_colors | The case colors for embeds | dict | null |
| case_icons | The case icons for embeds | dict | null |

## Configuration example
From [Zep by Dex](https://github.com/shoaibsajid1/Zeppelin)
```yaml
cases:
  config:
    log_automatic_actions: true
    case_log_channel: "854373344232865832"
    show_relative_times: true
    relative_time_cutoff: 7d
    case_colors:
      warn: fdfd96
      ban: ff6666
      unban: 77dd77
      note: white 
      kick: ffb347 
      mute: ff6666
      unmute: 77dd77 
      deleted: orange
      softban: ff6666 
    case_icons:
      warn: ":warning:"
      ban: ":hammer:"
      unban: ":green_circle:"
      note: ":pencil:"
      kick: ":boot:"
      mute: ":mute:"
      unmute: ":green_circle:"
      deleted: ":no_entry:"
      softban: ":boot:"
```
## Configuration example
To enable this plugin with default configuration, add `cases: {}` to the `plugins` list in your config
```yaml
cases:
  config:
    log_automatic_actions: true
    case_log_channel: null
    show_relative_times: true
    relative_time_cutoff: 7d
    case_colors: null
    case_icons: null
```
Name in config: `companion_channels`

Set up 'companion channels' between text and voice channels. Once set up, any time a user joins one of the specified voice channels, they'll get channel permissions applied to them for the text channels.

## Configuration options
| Option | Description | Type | Default |
|--------|-------------|------|---------|
| entries | All of the companion channels entries, you can have mulitple entries | dict | {} |

## Entries configuration options
| Option | Description | Type |
|--------|-------------|------|
| voice_channel_ids | The specified voice channels. | list |
| text_channel_ids | The specified text channels | list |
| permissions | The permissions to apply to the text channels, you can calculate this [here](https://discordapi.com/permissions.html) | int |
| enabled | If the entry is enabled | boolean |

## Configuration example
```yaml
companion_channels:
  config:
    entries:
      entry1: # You can name this anything, and you have multiple of them.
        voice_channel_ids:
          - ¨103923829083920¨
          - ¨103923829083920¨
          # The voice channel IDs go above here.
        text_channel_ids:
          - ¨202989920989239¨
          # All of the text channels go here
        permissions: 1024
        enabled: true
```
## Default configuration
To enable this plugin with default configuration, add `companion_channels: {}` to the `plugins` list in config
```yaml
companion_channels:
  config:
    entries: {}
```
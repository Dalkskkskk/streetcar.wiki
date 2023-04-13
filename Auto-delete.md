Plugin name: `auto-delete`

Automatically deletes messages from a channel after a delay

## Configuration options

| Option | Description | Type | Default |
|--------|-------------|------|---------|
| enabled | Whether if auto-delete is enabled | boolean | `false`
| delay | How long it will take to delete the message | delay | `5s` |

## Example configuration
```yaml
auto_delete:
  config:
    enabled: false
    delay: 5s
  overrides:
    - channel: "109672661671505920" #channel id
      config:
        enabled: true
        delay: 5s
    - level: '>=50' #mods are not affected as its disabled for them
      config:
        enabled: false
```
## Default configuration
To enable this plugin with default configuration, add `auto_delete: {}` to the plugins list in config
```yaml
auto_delete:
  config:
    enabled: false
    delay: 5s
```
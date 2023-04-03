Name in config: `auto_reactions`

Allows setting up automatic reactions to all new messages on a channel
## Commands
| Name | Description | Permission | Usage |
|------|-------------|------------|-------|
| `!auto_reactions <channel> <reactions...>` | Adds a auto-reaction to your server | `can_manage` | `!auto_reactions 629990160477585428 👍 👎` |
| `!auto_reactions disable <channelId>` | Disables a auto-reaction in your server | `can_manage` | `!auto_reactions disable 629990160477585428` |

## Configuration options
| Option | Description | Type | Default |
|--------|-------------|------|---------|
| can_manage | Permission to add or disable auto-reactions in your server | boolean | `false` |

## Example (and default) configuration
```yaml
auto_reactions:
  config:
    can_manage: false
  overrides:
    - level: '>=100'
      config:
        can_manage: true
```
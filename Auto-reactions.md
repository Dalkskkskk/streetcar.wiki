Name in config: `auto_reactions`

Allows setting up automatic reactions to all new messages on a channel
## Commands
| Name | Description | Permission | Usage |
|------|-------------|------------|-------|
| `!auto_reactions <channel> <reactions...>` | Adds auto-reactions to the specified channel | `can_manage` | `!auto_reactions 629990160477585428 👍 👎` OR `!auto_reactions #suggestions 👍 👎` |
| `!auto_reactions disable <channelId>` | Removes auto-reactions in the specified channel | `can_manage` | `!auto_reactions disable 629990160477585428` OR `!auto_reactions disable #suggestions` |

## Configuration options
| Option | Description | Type | Default |
|--------|-------------|------|---------|
| can_manage | Permission for `!auto_reactions`| boolean | `false` |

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
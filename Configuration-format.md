This is the basic format of the bot configuration for a guild. The basic breakdown is:

- Prefix (i.e. what character is preceding each command)
- Success and error emojis (see [Success and error emojis](success-and-error-emojis) for more info)
- Permission levels (see [Permissions](permissions) for more info)
- Plugin-specific configuration (see [Plugin configuration](plugin-configuration) for more info)

```yaml
prefix: "!"

success_emoji: ":ok_hand:"
error_emoji: ":warning:"

# role id: level
levels:
  "172949857164722176": 100 # Example admin
  "172950000412655616": 50 # Example mod

plugins:
  mod_plugin:
    config:
      kick_message: 'You have been kicked'
      can_kick: false
    overrides:
      - level: '>=50'
        config:
          can_kick: true
      - level: '>=100'
        config:
          kick_message: 'You have been kicked by an admin'
```
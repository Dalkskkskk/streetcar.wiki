Name in config: `welcome_message`

The welcome message plugin lets you set up your server's welcome messages.

## Configuration options
| Option | Description | Type | Default |
|--------|-------------|------|---------|
| send_dm | Whether to send a DM to the user with this exact message. | boolean | false |
| send_to_channel | The channel to send the welcome message to | string | null |
| message | The welcome message to send when a user joins the server. Currently, embeds are not supported. | string | null |

## Configuration example
```yaml
welcome_message:
  config:
    send_dm: false
    send_to_channel: "1072981000512094230"
    message: |-
      Welcome to the server <{user.id}>
      Make sure to read the <#1090446921845444738>!
```
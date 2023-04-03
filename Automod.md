Name in config: `automod`

Allows specifying automated actions in response to triggers. Example use cases include word filtering and spam prevention.

## Commands
| Name | Description | Permission | Usage |
|------|-------------|------------|-------|
| `!antiraid <level>` | Sets the anti-raid level | `can_set_antiraid` | `!antiraid high` |
| `!antiraid` | Displays what level the antiraid is at. | `can_view_antiraid` | `!antiraid` |
| `!antiraid clear / !antiraid reset / !antiraid none / !antiraid off` | Turns antiraid off | `can_set_antiraid` | `!antiraid clear` |

## Configuration options
| Option | Description | Type | Default |
|--------|-------------|------|---------|
| rules | All of the automod rules for the server | dict | None |
| antiraid_levels | The anti-raid levels for your server | list | [low, medium, high] |
| can_set_antiraid | Permission for `!antiraid <level>` and `!antiraid clear` | boolean | false |
| can_view_antiraid | Permission for `!antiraid` | boolean | false |

## Rules configuration options
| Option | Description | Type |
|--------|-------------|------|
| enabled | If the rule is enabled | boolean |
| name | The name of the rule, this can be set to nothing, since you set the rule name in the rule | string |
| affects_bots | If this rule will affect bots | boolean |
| affects_self | If this rule will affect Streetcar | boolean |
| triggers | The stuff that triggers the automod action | dict |
| actions | The actions that Streetcar should take if someone breaks the automod rule | dict |

## Triggers
These are the triggers for automod rules, and their options. You can set as much triggers in a automod rule as you want.

### any_message
Litterly any message sent on the server.

### match_words
| Option | Description | Type |
|--------|-------------|------|
| words | The words to look out for | list |
| case_sensitive | If the rule is case_sensitive | boolean |
| only_full_words | If it's only the full word | boolean |
| normalize | Note from the Streetcar team: we dont know what this does, just set it as true | boolean |
| loose_matching | If the trigger can be activated by only saying a set amount or smt | boolean |
| loose_matching_threshold | If loose_matching is enabled, by how much until its triggered | int |
| strip_markdown | Does it ignore markdown? | boolean |
| match_messages | If you want it to censor messages | boolean |
| match_embeds | If you want it to censor embeds. | boolean |
| match_visable_names | If you want it to censor visable names (It will only work once someone sends a message) | boolean |
| match_usernames | If you want it to censor usernames (It will only work once someone sends a message) | boolean |
| match_nicknames | If you want it to censor nicknames (It will only work once someone sends a message) | boolean |
| match_custom_status | If you want it to censor custom statuses (It will only work once someone sends a message) | boolean |

### match_regex
| Option | Description | Type |
|--------|-------------|------|
| patterns | Regex patterns to look out for | list |
| case_sensitive | If the rule is case_sensitive | boolean |
| normalize | Note from the Streetcar team: we dont know what this does, just set it as true | boolean |
| strip_markdown | Does it ignore markdown? | boolean |
| match_messages | If you want it to censor messages | boolean |
| match_embeds | If you want it to censor embeds. | boolean |
| match_visable_names | If you want it to censor visable names (It will only work once someone sends a message) | boolean |
| match_usernames | If you want it to censor usernames (It will only work once someone sends a message) | boolean |
| match_nicknames | If you want it to censor nicknames (It will only work once someone sends a message) | boolean |
| match_custom_status | If you want it to censor custom statuses (It will only work once someone sends a message) | boolean |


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

### match_invites
| Option | Description | Type |
|--------|-------------|------|
| include_guilds | Guilds to censor | list |
| exclude_guilds | Guilds to not censor | list |
| include_invite_codes | Certain invite codes to censor, i.e. discord-api | list |
| exclude_invite_codes | Certain invite codes to not censor, i.e. discord-api | list |
| allow_group_dm_invites | If you want to censor Group Invites. If you don´t know what group invites are, look at [this discord article](https://support.discord.com/hc/en-us/articles/360004851252-Instant-Invite-102-Group-Invites) | boolean
| match_messages | If you want it to censor messages | boolean |
| match_embeds | If you want it to censor embeds. | boolean |
| match_visable_names | If you want it to censor visable names (It will only work once someone sends a message) | boolean |
| match_usernames | If you want it to censor usernames (It will only work once someone sends a message) | boolean |
| match_nicknames | If you want it to censor nicknames (It will only work once someone sends a message) | boolean |
| match_custom_status | If you want it to censor custom statuses (It will only work once someone sends a message) | boolean |

### match_links
| Option | Description | Type |
|--------|-------------|------|
| include_domains | Domains to censor | list |
| exclude_domains | Domains to not censor | list |
| include_subdomains | If you want to include subdomains, i.e. subdomain.example.com | boolean |
| include_words | Words in domains and links that you want to censor | list |
| exclude_words | Words in domains and links that you don't want to censor | list |
| include_regex | Regex in domains and links that you want want to censor | list |
| exclude_regex | Regex in domains and links that you don't want to censor | list |
| phisherman | For more information, see the [phisherman plugin](phisherman) | dict |

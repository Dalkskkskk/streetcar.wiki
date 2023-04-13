Name in config: `automod`

Allows specifying automated actions in response to triggers. Example use cases include word filtering and spam prevention.

## Commands
| Name | Description | Permission | Usage |
|------|-------------|------------|-------|
| `!antiraid [level]` | Sets the anti-raid level, if no level is specified, it will display what level anti-raid is at. | `can_set_antiraid` | `!antiraid high` OR `!antiraid` |
| `!antiraid clear / !antiraid reset / !antiraid none / !antiraid off` | Turns antiraid off | `can_set_antiraid` | `!antiraid clear` |

## Configuration options
| Option | Description | Type | Default |
|--------|-------------|------|---------|
| rules | A mapping for automod ruels | dict | None |
| antiraid_levels | The anti-raid levels for your server | list | [low, medium, high] |
| can_set_antiraid | Permission for `!antiraid <level>` and `!antiraid clear` | boolean | false |
| can_view_antiraid | Permission for `!antiraid` | boolean | false |

### `rules`
| Option | Description | Type |
|--------|-------------|------|
| enabled | Whether if the rule is enabled | boolean |
| name | The name of the rule, this can be set to null. | string |
| affects_bots | Whether if this rule will affect bots | boolean |
| affects_self | Whether if this rule will affect Streetcar | boolean |
| triggers | A mapping for the triggers, that trigger this rule. | dict |
| actions | A mapping for what Streetcar should do if a trigger is triggered. | dict |

### `triggers`
These are the triggers for automod rules, and their options. You can set as much triggers in a automod rule as you want.

#### `any_message`
Any message sent on the server.

#### `match_words`
| Option | Description | Type |
|--------|-------------|------|
| words | A list of words to look out for | list |
| case_sensitive | Whether if it's case-sensitive | boolean |
| only_full_words | Whether it's only the full word | boolean |
| normalize | Note from the Streetcar team: we don't know what this does, just set it as true | boolean |
| loose_matching | Whether the trigger can be activated by only saying a set amount | boolean |
| loose_matching_threshold | If loose_matching is enabled, by how much until its triggered | int |
| strip_markdown | Whether if it ignores markdown | boolean |
| match_messages | Whether if it censors messages | boolean |
| match_embeds | Whether if it censors embeds. | boolean |
| match_visable_names | Whether if it censors visible names (It will only work once someone sends a message) | boolean |
| match_usernames | Whether if it censors usernames (It will only work once someone sends a message) | boolean |
| match_nicknames | Whether if it censors nicknames (It will only work once someone sends a message) | boolean |
| match_custom_status | Whether if it censors custom statuses (It will only work once someone sends a message) | boolean |

#### `match_regex`
| Option | Description | Type |
|--------|-------------|------|
| patterns | A list of regex patterns to look out for | list |
| case_sensitive | Whether the rule is case_sensitive | boolean |
| normalize | Note from the Streetcar team: we dont know what this does, just set it as true | boolean |
| strip_markdown | Whether if it ignores markdown | boolean |
| match_messages | Whether if it censors messages | boolean |
| match_embeds | Whether if it censors embeds. | boolean |
| match_visable_names | Whether if it censors visible names (It will only work once someone sends a message) | boolean |
| match_usernames | Whether if it censors usernames (It will only work once someone sends a message) | boolean |
| match_nicknames | Whether if it censors nicknames (It will only work once someone sends a message) | boolean |
| match_custom_status | Whether if it censors custom statuses (It will only work once someone sends a message) | boolean |

#### `match_invites`
| Option | Description | Type |
|--------|-------------|------|
| include_guilds | Guilds to censor | list |
| exclude_guilds | Guilds to not censor | list |
| include_invite_codes | Certain invite codes to censor, i.e. discord-api | list |
| exclude_invite_codes | Certain invite codes to not censor, i.e. discord-api | list |
| allow_group_dm_invites | If you want to censor Group Invites. If you don´t know what group invites are, look at [this discord article](https://support.discord.com/hc/en-us/articles/360004851252-Instant-Invite-102-Group-Invites) | boolean
| match_messages | Whether if it censors messages | boolean |
| match_embeds | Whether if it censors embeds. | boolean |
| match_visable_names | Whether if it censors visible names (It will only work once someone sends a message) | boolean |
| match_usernames | Whether if it censors usernames (It will only work once someone sends a message) | boolean |
| match_nicknames | Whether if it censors nicknames (It will only work once someone sends a message) | boolean |
| match_custom_status | Whether if it censors custom statuses (It will only work once someone sends a message) | boolean |

#### `match_links`
| Option | Description | Type |
|--------|-------------|------|
| include_domains | Domains to blacklist | list |
| exclude_domains | Domains to whitelist | list |
| include_subdomains | Whether to include subdomains, i.e. subdomain.example.com | boolean |
| include_words | Words in domains and links that you want to censor | list |
| exclude_words | Words in domains and links that you don't want to censor | list |
| include_regex | Regex in domains and links that you want want to censor | list |
| exclude_regex | Regex in domains and links that you don't want to censor | list |
| phisherman | For more information, see the [phisherman plugin](phisherman) | dict |
| only_real_links | Whether it censors only real links | boolean |
| match_messages | Whether if it censors messages | boolean |
| match_embeds | Whether if it censors embeds. | boolean |
| match_visable_names | Whether if it censors visible names (It will only work once someone sends a message) | boolean |
| match_usernames | Whether if it censors usernames (It will only work once someone sends a message) | boolean |
| match_nicknames | Whether if it censors nicknames (It will only work once someone sends a message) | boolean |
| match_custom_status | Whether if it censors custom statuses (It will only work once someone sends a message) | boolean |

#### `match_attachment_type`
| Option | Description | Type |
|--------|-------------|------|
| filetype_blacklist | The filetypes to blacklist, e.g. MP4 | list |
| blacklist_enabled | Wheather the blacklist is enabled | boolean |
| filetype_whitelist | The filetypes to whitelistlist, e.g. MP4 | list |
| whitelist_enabled | Wheather the whitelist is enabled | boolean |

#### `member_join`
| Option | Description | Type |
|--------|-------------|------|
| only_new | Wheather to include only new users | boolean |
| new_threshold | How long until a user is considered "not new" | time |

#### `member_leave`
When a member leaves

#### `role_added`
Add the role(s) to lookout for beside this configuration option, for example:
```yaml
      role_added: [00000000000000]
```
You can also add multiple roles, just separate them by commas.


#### `role_removed`
Add the role(s) to lookout for beside this configuration option, for example:
```yaml
      role_removed: [00000000000000]
```
You can also add multiple roles, just separate them by commas.

#### `message_spam`
| Option | Description | Type |
|--------|-------------|------|
| amount | 
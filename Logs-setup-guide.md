# Logs

Logs are a feature in Streetcar that most Discord bots have. But unlike most Discord bots, you can customize everything about this logging plugin, and do certain things that you can't with other bots, like:

- Send logs in multiple channels
- Customize the logging messages

## Examples

### Normal logs
These are the default logs that come with Streetcar. 

<details>
  <summary>Click here to see the example</summary>

```yaml
plugins:
  logs:
    config:
      channels: {}
      format:
        timestamp: __NO_TIMESTAMP__
        MEMBER_NOTE: "{timestamp} \U0001F58A Note added on {userMention(user)} by {userMention(mod)}"
        MEMBER_WARN: '{timestamp} ⚠️ {userMention(member)} was warned by {userMention(mod)}'
        MEMBER_MUTE: "{timestamp} \U0001F507 {userMention(user)} was muted indefinitely by {userMention(mod)}"
        MEMBER_TIMED_MUTE: "{timestamp} \U0001F507 {userMention(user)} was muted for **{time}** by {userMention(mod)}"
        MEMBER_UNMUTE: "{timestamp} \U0001F50A {userMention(user)} was unmuted by {userMention(mod)}"
        MEMBER_TIMED_UNMUTE: "{timestamp} \U0001F50A {userMention(user)} was scheduled to be unmuted in **{time}** by {userMention(mod)}"
        MEMBER_MUTE_EXPIRED: "{timestamp} \U0001F50A {userMention(member)}'s mute expired"
        MEMBER_KICK: "{timestamp} \U0001F462 {userMention(user)} was kicked by {userMention(mod)}"
        MEMBER_BAN: "{timestamp} \U0001F528 {userMention(user)} was banned by {userMention(mod)}"
        MEMBER_UNBAN: "{timestamp} \U0001F513 User (`{userId}`) was unbanned by {userMention(mod)}"
        MEMBER_FORCEBAN: "{timestamp} \U0001F528 User (`{userId}`) was forcebanned by {userMention(mod)}"
        MEMBER_SOFTBAN: "{timestamp} \U0001F528 {userMention(member)} was softbanned by {userMention(mod)}"
        MEMBER_JOIN: "{timestamp} \U0001F4E5 {new} {userMention(member)} joined (created {account_age} ago)"
        MEMBER_LEAVE: "{timestamp} \U0001F4E4 {userMention(member)} left the server"
        MEMBER_ROLE_ADD: "{timestamp} \U0001F511 {userMention(member)} received roles: **{roles}**"
        MEMBER_ROLE_REMOVE: "{timestamp} \U0001F511 {userMention(member)} lost roles: **{roles}**"
        MEMBER_ROLE_CHANGES: "{timestamp} \U0001F511 {userMention(member)} had role changes: received **{addedRoles}**, lost **{removedRoles}**"
        MEMBER_NICK_CHANGE: >-
          {timestamp} ✏ {userMention(member)}: nickname changed from **{oldNick}**
          to **{newNick}**
        MEMBER_USERNAME_CHANGE: >-
          {timestamp} ✏ {userMention(user)}: username changed from **{oldName}**
          to **{newName}**
        MEMBER_RESTORE: "{timestamp} \U0001F4BF Restored {restoredData} for {userMention(member)} on rejoin"
        MEMBER_TIMED_BAN: "{timestamp} \U0001F528 {userMention(user)} was tempbanned by {userMention(mod)} for {banTime}"
        MEMBER_TIMED_UNBAN: "{timestamp} \U0001F513 User (`{userId}`) was automatically unbanned by {userMention(mod)} after a tempban for {banTime}"
        CHANNEL_CREATE: "{timestamp} \U0001F58A Channel {channelMention(channel)} was created"
        CHANNEL_DELETE: "{timestamp} \U0001F5D1 Channel {channelMention(channel)} was deleted"
        CHANNEL_UPDATE: |-
          {timestamp} ✏ Channel {channelMention(newChannel)} was edited. Changes:
          {differenceString}
        THREAD_CREATE: "{timestamp} \U0001F58A Thread {channelMention(thread)} was created in channel <#{thread.parentId}>"
        THREAD_DELETE: "{timestamp} \U0001F5D1 Thread {channelMention(thread)} was deleted/archived from channel <#{thread.parentId}>"
        THREAD_UPDATE: |-
          {timestamp} ✏ Thread {channelMention(newThread)} was edited. Changes:
          {differenceString}
        ROLE_CREATE: "{timestamp} \U0001F58A Role **{role.name}** (`{role.id}`) was created"
        ROLE_DELETE: "{timestamp} \U0001F58A Role **{role.name}** (`{role.id}`) was deleted"
        ROLE_UPDATE: "{timestamp} \U0001F58A Role **{newRole.name}** (`{newRole.id}`) was edited. Changes:\n{differenceString}"
        MESSAGE_EDIT: >-
          {timestamp} ✏ {userMention(user)} edited their message (`{after.id}`) in
          {channelMention(channel)}:

          **Before:**{messageSummary(before)}**After:**{messageSummary(after)}
        MESSAGE_DELETE: "{timestamp} \U0001F5D1 Message (`{message.id}`) from {userMention(user)} deleted in {channelMention(channel)} (originally posted at **{messageDate}**):{messageSummary(message)}"
        MESSAGE_DELETE_BULK: "{timestamp} \U0001F5D1 **{count}** messages by {authorIds} deleted in {channelMention(channel)} ({archiveUrl})"
        MESSAGE_DELETE_BARE: "{timestamp} \U0001F5D1 Message (`{messageId}`) deleted in {channelMention(channel)} (no more info available)"
        MESSAGE_DELETE_AUTO: "{timestamp} \U0001F5D1 Auto-deleted message (`{message.id}`) from {userMention(user)} in {channelMention(channel)} (originally posted at **{messageDate}**):{messageSummary(message)}"
        VOICE_CHANNEL_JOIN: "{timestamp} \U0001F399 \U0001F535 {userMention(member)} joined {channelMention(channel)}"
        VOICE_CHANNEL_MOVE: "{timestamp} \U0001F399 ↔ {userMention(member)} moved from {channelMention(oldChannel)} to {channelMention(newChannel)}"
        VOICE_CHANNEL_LEAVE: "{timestamp} \U0001F399 \U0001F534 {userMention(member)} left {channelMention(channel)}"
        VOICE_CHANNEL_FORCE_MOVE: "{timestamp} \U0001F399 ✍ {userMention(member)} was moved from **{oldChannel.name}** to **{newChannel.name}** by {userMention(mod)}"
        VOICE_CHANNEL_FORCE_DISCONNECT: "{timestamp} \U0001F399 \U0001F6AB {userMention(member)} was forcefully disconnected from **{oldChannel.name}** by {userMention(mod)}"
        STAGE_INSTANCE_CREATE: "{timestamp} \U0001F4E3 Stage Instance `{stageInstance.topic}` was created in Stage Channel <#{stageChannel.id}>"
        STAGE_INSTANCE_DELETE: "{timestamp} \U0001F4E3 Stage Instance `{stageInstance.topic}` was deleted in Stage Channel <#{stageChannel.id}>"
        STAGE_INSTANCE_UPDATE: "{timestamp} \U0001F4E3 Stage Instance `{newStageInstance.topic}` was edited in Stage Channel <#{stageChannel.id}>. Changes:\n{differenceString}"
        EMOJI_CREATE: >-
          {timestamp} {emoji.mention} Emoji **{emoji.name}** (`{emoji.id}`) was
          created
        EMOJI_DELETE: "{timestamp} \U0001F44B Emoji **{emoji.name}** (`{emoji.id}`) was deleted"
        EMOJI_UPDATE: >-
          {timestamp} {newEmoji.mention} Emoji **{newEmoji.name}**
          (`{newEmoji.id}`) was updated. Changes:

          {differenceString}
        STICKER_CREATE: "{timestamp} \U0001F5BC️ Sticker `{sticker.name} ({sticker.id})` was created. Description: `{sticker.description}` Format: {emoji.format}"
        STICKER_DELETE: "{timestamp} \U0001F5BC️ Sticker `{sticker.name} ({sticker.id})` was deleted."
        STICKER_UPDATE: "{timestamp} \U0001F5BC️ Sticker `{newSticker.name} ({sticker.id})` was updated. Changes:\n{differenceString}"
        COMMAND: "{timestamp} \U0001F916 {userMention(member)} used command in {channelMention(channel)}:\n`{command}`"
        MESSAGE_SPAM_DETECTED: "{timestamp} \U0001F6D1 {userMention(member)} spam detected in {channelMention(channel)}: {description} (more than {limit} in {interval}s)\n{archiveUrl}"
        OTHER_SPAM_DETECTED: "{timestamp} \U0001F6D1 {userMention(member)} spam detected: {description} (more than {limit} in {interval}s)"
        CENSOR: "{timestamp} \U0001F6D1 Censored message (`{message.id}`) from {userMention(user)} in {channelMention(channel)}: {reason}:\n```{messageText}```"
        CLEAN: "{timestamp} \U0001F6BF {userMention(mod)} cleaned **{count}** message(s) in {channelMention(channel)}\n{archiveUrl}"
        CASE_CREATE: >-
          {timestamp} ✏ {userMention(mod)} manually created new **{caseType}**
          case (#{caseNum})
        CASE_DELETE: >-
          {timestamp} ✂️ **Case #{case.case_number}** was deleted by
          {userMention(mod)}
        MASSUNBAN: '{timestamp} ⚒ {userMention(mod)} mass-unbanned {count} users'
        MASSBAN: '{timestamp} ⚒ {userMention(mod)} massbanned {count} users'
        MASSMUTE: "{timestamp} \U0001F4E2\U0001F6AB {userMention(mod)} massmuted {count} users"
        MEMBER_JOIN_WITH_PRIOR_RECORDS: >-
          {timestamp} ⚠ {userMention(member)} joined with prior records. Recent
          cases:

          {recentCaseSummary}
        CASE_UPDATE: >-
          {timestamp} ✏ {userMention(mod)} updated case #{caseNumber} ({caseType})
          with note:

          ```{note}```
        MEMBER_MUTE_REJOIN: '{timestamp} ⚠ Reapplied active mute for {userMention(member)} on rejoin'
        SCHEDULED_MESSAGE: >-
          {timestamp} ⏰ {userMention(author)} scheduled a message to be posted to
          {channelMention(channel)} on {datetime}
        SCHEDULED_REPEATED_MESSAGE: >-
          {timestamp} ⏰ {userMention(author)} scheduled a message to be posted to
          {channelMention(channel)} on {datetime}, repeated {repeatDetails}
        REPEATED_MESSAGE: >-
          {timestamp} ⏰ {userMention(author)} scheduled a message to be posted to
          {channelMention(channel)} {repeatDetails}
        POSTED_SCHEDULED_MESSAGE: "{timestamp} \U0001F4E8 Posted scheduled message (`{messageId}`) to {channelMention(channel)} as scheduled by {userMention(author)}"
        BOT_ALERT: '{timestamp} ⚠ **BOT ALERT:** {tmplEval(body)}'
        DM_FAILED: "{timestamp} \U0001F6A7 Failed to send DM ({source}) to {userMention(user)}"
        AUTOMOD_ACTION: "{timestamp} \U0001F916 Automod rule **{rule}** triggered by {userMention(users)}\n{matchSummary}\nActions taken: **{actionsTaken}**"
        SET_ANTIRAID_USER: '{timestamp} ⚔ {userMention(user)} set anti-raid to **{level}**'
        SET_ANTIRAID_AUTO: '{timestamp} ⚔ Anti-raid automatically set to **{level}**'
      ping_user: true
      allow_user_mentions: false
      timestamp_format: '[<t:]X[>]'
      include_embed_timestamp: true
    overrides:
      - level: '>=50'
        config:
          ping_user: false
```
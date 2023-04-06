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

</details>

### Embed logs

> ⚠️ Embed logs hurt Streetcar, and they generally aren't recommended.

This example is from [The Hangar's Zeppelin Selfhost Documentation.](https://zeppelin.wiki/config/logs/embed_logs)

<details>
  <summary>Click here to see the example</summary>

```yaml
plugins:
  # [...]

  logs:
    config:
      # [...]

      ping_user: true
      allow_user_mentions: false
      include_embed_timestamp: true
      format:
        timestamp: ""
        CASE_CREATE: >-
          ✏ {userMention(mod)} manually created new **{caseType}** case
          (#{caseNum})

        CASE_DELETE:
          embed:
            description: |-
              <:status_busy:907236237532856380> `[{case.case_number}]`**case deleted** by {userMention(mod)}
            color: 0xff6666 #pastel red
            thumbnail:
              url: "{mod.avatarURL}"

        CASE_UPDATE:
          embed:
            description: |-
              <a:store:907962521711956008> `[{caseNumber}]` `[{caseType}]` **case updated** by {userMention(mod)} with note: {if(gt(strlen(note), 2040), concat(slice(note, 0, 2040), " [...]"), note)}
            color: 0xffb347 #pastel orange
            thumbnail:
              url: "{mod.avatarURL}"

        BOT_ALERT:
          embed:
            description: |-
              <:warn:907937810735067176> **Bot alert**
              {tmplEval(body)}
            color: 0xffb347 #pastel orange

        DM_FAILED:
          embed:
            description: |-
              :construction: **Failed to send DM** to {if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))}
              Source: {source}
            thumbnail:
              url: "{user.avatarURL}"

        # MODERATION
        MEMBER_NOTE:
          embed:
            description: |-
              :notepad_spiral: `[{caseNumber}]` **note** on {if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} by {userMention(mod)}
            color: 0xffb347 #pastel orange
            thumbnail:
              url: "{user.avatarURL}"

        MEMBER_WARN:
          embed:
            description: |-
              <:warn2:907942967329824778> `[{caseNumber}]` **{if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} warned** by {userMention(mod)} {if(eq(reason, ""), "", concat("for reason: `", if(gt(strlen(reason), 3000), concat(slice(reason, 0, 3000), " [...]"), reason), "`"))}
            color: 0xfdfd96 #pastel yellow
            thumbnail:
              url: "{member.avatarURL}"

        MEMBER_MUTE:
          embed:
            description: |-
              <:mute:907774320426778645> `[{caseNumber}]` **{if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} muted forever** by {userMention(mod)} {if(eq(reason, ""), "", concat("for reason: `", if(gt(strlen(reason), 3000), concat(slice(reason, 0, 3000), " [...]"), reason), "`"))}
            color: 0xff6666 #pastel red
            thumbnail:
              url: "{user.avatarURL}"

        MEMBER_TIMED_MUTE:
          embed:
            description: |-
              <:mute:907774320426778645> `[{caseNumber}]` **{if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} muted** for {time} by {userMention(mod)} {if(eq(reason, ""), "", concat("for reason: `", if(gt(strlen(reason), 3000), concat(slice(reason, 0, 3000), " [...]"), reason), "`"))}
            color: 0xff6666 #pastel red
            thumbnail:
              url: "{user.avatarURL}"

        MASSMUTE: "<:mute:907774320426778645> {userMention(mod)} massmuted {count} users"

        MEMBER_UNMUTE:
          embed:
            description: |-
              <:vc_connect:907774222728826981> `[{caseNumber}]` **{if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} was unmuted** by {userMention(mod)}> {if(eq(reason, ""), "", concat("for reason: `", if(gt(strlen(reason), 3000), concat(slice(reason, 0, 3000), " [...]"), reason), "`"))}
            color: 0x77dd77 #pastel green
            thumbnail:
              url: "{user.avatarURL}"

        MEMBER_TIMED_UNMUTE:
          embed:
            description: |-
              <:vc_connect:907774222728826981> **{if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} was scheduled to be unmuted in** {time} by {userMention(mod)}.
            color: 0x77dd77 #pastel green
            thumbnail:
              url: "{user.avatarURL}"

        MEMBER_MUTE_EXPIRED:
          embed:
            description: |-
              <:vc_connect:907774222728826981> {if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))}'s **mute expired**
            color: 0xfdfd96 #pastel yellow
            thumbnail:
              url: "{member.avatarURL}"

        MEMBER_KICK:
          embed:
            description: |-
              <:kick:907937608083079169> `[{caseNumber}]` **{if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} was kicked** by {userMention(mod)} {if(eq(reason, ""), "", concat("for reason: `", if(gt(strlen(reason), 3000), concat(slice(reason, 0, 3000), " [...]"), reason), "`"))}
            color: 0xffb347 #pastel orange
            thumbnail:
              url: "{user.avatarURL}"

        MEMBER_BAN:
          embed:
            description: |-
              <:ban:907937629494992916> `[{caseNumber}]` **{if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} was banned** by {userMention(mod)} {if(eq(reason, ""), "", concat("for reason: `", if(gt(strlen(reason), 3000), concat(slice(reason, 0, 3000), " [...]"), reason), "`"))}
            color: 0xff6666 #pastel red
            thumbnail:
              url: "{user.avatarURL}"

        MEMBER_TIMED_BAN:
          embed:
            description: |-
              <:ban:907937629494992916> `[{caseNumber}]` **{if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} was temp banned** for {banTime} by {userMention(mod)} {if(eq(reason, ""), "", concat("for reason: `", if(gt(strlen(reason), 3000), concat(slice(reason, 0, 3000), " [...]"), reason), "`"))}
            color: 0xff6666 #pastel red
            thumbnail:
              url: "{user.avatarURL}"

        MEMBER_FORCEBAN:
          embed:
            description: |-
              <:ban:907937629494992916> `[{caseNumber}]` **{if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} was force banned** by {userMention(mod)} {if(eq(reason, ""), "", concat("for reason: `", if(gt(strlen(reason), 3000), concat(slice(reason, 0, 3000), " [...]"), reason), "`"))}
            color: 0xff6666 #pastel red
            thumbnail:
              url: "{user.avatarURL}"

        MASSBAN:
          embed:
            description: |-
              <:ban:907937629494992916> **{userMention(mod)} massbanned {count} users**
            color: 0xff6666 #pastel red
            thumbnail:
              url: "{mod.avatarURL}"

        MEMBER_SOFTBAN:
          embed:
            description: |-
              <:ban:907937629494992916> `[{caseNumber}]` **{if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))}** (created {account_age} ago) **softbanned** by {userMention(mod)}
            color: 0xff6666 #pastel red
            thumbnail:
              url: "{member.avatarURL}"

        MEMBER_UNBAN:
          embed:
            description: |-
              <:unban:907937553989111839> `[{caseNumber}]` **{if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} was unbanned** by {userMention(mod)} {if(eq(reason, ""), "", concat("for reason: `", if(gt(strlen(reason), 3000), concat(slice(reason, 0, 3000), " [...]"), reason), "`"))}
            color: 0x77dd77 #pastel green
            thumbnail:
              url: "{user.avatarURL}"

        MEMBER_TIMED_UNBAN:
          embed:
            description: |-
              <:unban:907937553989111839> `[{caseNumber}]` **{if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} Unbanned** by {userMention(mod)}. 
              The original ban time was {banTime}
            color: 0x77dd77 #pastel green
            thumbnail:
              url: "{user.avatarURL}"

        MASSUNBAN:
          embed:
            description: |-
              <:unban:907937553989111839> **{userMention(mod)} mass unbanned {count} users**
            color: 0x77dd77 #pastel green
            thumbnail:
              url: "{mod.avatarURL}"

        MEMBER_JOIN:
          embed:
            description: |-
              <:server_join:907937760080429076> {if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} **joined**
              Created {account_age} ago
            color: 0x77dd77 #pastel green
            thumbnail:
              url: "{member.avatarURL}"

        MEMBER_JOIN_WITH_PRIOR_RECORDS:
          embed:
            description: |-
              :warning: **{userMention(member)}** joined with prior records
              Summary:{recentCaseSummary}
            color: 0xfdfd96 #pastel yellow
            thumbnail:
              url: "{member.avatarURL}"

        MEMBER_MUTE_REJOIN:
          embed:
            description: |-
              <:mute:907774320426778645> **{if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} rejoined with a active mute**
            color: 0xfdfd96 #pastel yellow
            thumbnail:
              url: "{member.avatarURL}"

        MEMBER_RESTORE:
          embed:
            description: |-
              <a:green_tick:907956110072360992> **Member restore** for {if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))}
              Data Restored: {restoredData}
            color: 0x77dd77 #pastel green
            thumbnail:
              url: "{member.avatarURL}"

        MEMBER_LEAVE:
          embed:
            description: |-
              <:server_leave:907937741109608460> **{if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} left the server**
              {if(and(member, member.joinedAt, gt(member.joinedAt, 0)), concat("<:server_join:907937760080429076> <t:", round(div(member.joinedAt, 1000), 0), ":F> <t:", round(div(member.joinedAt, 1000), 0), ":R>"))}
            color: 0xff6666 #pastel red
            thumbnail:
              url: "{member.avatarURL}"

        MEMBER_ROLE_ADD:
          embed:
            description: |-
              <:role_add:907774157536776234> **Roles added** to {if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))}: {roles}
            color: 0x77dd77 #pastel green
            thumbnail:
              url: "{member.avatarURL}"

        MEMBER_ROLE_REMOVE:
          embed:
            description: |-
              <:role_remove:907774114457063487> **Roles removed** from {if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))}: {roles}
            color: 0xff6666 #pastel red
            thumbnail:
              url: "{member.avatarURL}"

        MEMBER_ROLE_CHANGES:
          embed:
            description: |-
              <:role_change:907774141124460588> **Role changes** for {if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))}
              <:server_leave:907937741109608460> **{removedRoles}** 
              <:server_join:907937760080429076> **{addedRoles}**
            thumbnail:
              url: "{member.avatarURL}"

        MEMBER_NICK_CHANGE:
          embed:
            description: |-
              :pencil: **Nickname change** for {if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))}
              `{oldNick}` to **{newNick}**
            color: 0xffb347 #pastel orange
            thumbnail:
              url: "{member.avatarURL}"

        MEMBER_USERNAME_CHANGE:
          embed:
            description: |-
              :pencil: **User change** by {if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))}
              `{oldName}` to `{newName}`
            color: 0xffb347 #pastel orange
            thumbnail:
              url: "{user.avatarURL}"

        CHANNEL_CREATE:
          embed:
            description: |-
              <:channel_created:907773557675794483> **Channel created** <#{channel.id}>
            color: 0x77dd77 #pastel green

        CHANNEL_DELETE:
          embed:
            description: |-
              <:channel_deleted:907773557646434304> **Channel deleted** {channel.name}
            color: 0xff6666 #pastel red

        CHANNEL_UPDATE:
          embed:
            description: |-
              <:channel_updated:907773557650649120> **Channel edited**: {channelMention(newChannel)}
              Changes: {differenceString}
            color: 0xffb347 #pastel orange

        THREAD_CREATE:
          embed:
            description: |-
              <:thread_created:907773963017551933> Thread {channelMention(thread)} was created in channel <#{thread.parentId}>
            color: 0x77dd77 #pastel green

        THREAD_DELETE:
          embed:
            description: |-
              <:thread_deleted:907773934156533770> Thread {channelMention(thread)} was deleted/archived from channel <#{thread.parentId}>
            color: 0xff6666 #pastel red

        THREAD_UPDATE:
          embed:
            description: |-
              <:thread_updated:907773950329757757> Thread {channelMention(newThread)} was edited.
              Changes: {differenceString}
            color: 0xffb347 #pastel orange

        STAGE_INSTANCE_CREATE:
          embed:
            description: |-
              <:stage_created:907773828720119858> Stage Instance `{stageInstance.topic}` was created in <a:stage:907962521242173511>Stage Channel <#{stageChannel.id}>
            color: 0x77dd77 #pastel green

        STAGE_INSTANCE_DELETE:
          embed:
            description: |-
              <:stage_deleted:907773784235327529> Stage Instance `{stageInstance.topic}` was deleted in <a:stage:907962521242173511>Stage Channel <#{stageChannel.id}>
            color: 0xff6666 #pastel red

        STAGE_INSTANCE_UPDATE:
          embed:
            description: |-
              <:stage_updated:907773784726065282> Stage Instance `{newStageInstance.topic}` was edited in <a:stage:907962521242173511>Stage Channel <#{stageChannel.id}>.
              Changes: {differenceString}
            color: 0xffb347 #pastel orange

        EMOJI_CREATE:
          embed:
            description: |-
              {emoji.mention} Emoji **{emoji.name}** (`{emoji.id}`) was created
            color: 0x77dd77 #pastel green

        EMOJI_DELETE:
          embed:
            description: |-
              Emoji **{emoji.name}** (`{emoji.id}`) was deleted
            color: 0xff6666 #pastel red

        EMOJI_UPDATE:
          embed:
            description: |-
              {newEmoji.mention} Emoji **{newEmoji.name}** (`{newEmoji.id}`) was updated. 
              Changes:
              {differenceString}
            color: 0xffb347 #pastel orange

        STICKER_CREATE:
          embed:
            description: |-
              Sticker `{sticker.name} ({sticker.id})` was created. {if(eq(sticker.description, ""), "", concat("Description: `", sticker.description, "`"))} Format: {sticker.format}
            color: 0x77dd77 #pastel green

        STICKER_DELETE:
          embed:
            description: |-
              Sticker `{sticker.name} ({sticker.id})` was deleted.
            color: 0xff6666 #pastel red

        STICKER_UPDATE:
          embed:
            description: |-
              Sticker `{newSticker.name} ({sticker.id})` was updated.
              Changes: {differenceString}
            color: 0xffb347 #pastel orange

        ROLE_CREATE:
          embed:
            description: |-
              <:role_created:907774081401761852> **Role created**
              <@&{role.id}> **{role.name}**
            color: 0x77dd77 #pastel green

        ROLE_DELETE:
          embed:
            description: |-
              <:role_deleted:907774043925647451> **Role deleted**
              **{role.name}** `{role.id}`
            color: 0xff6666 #pastel red

        ROLE_UPDATE:
          embed:
            description: |-
              <:role_updated:907774060509954058> **Role updated**
              Role **{newRole.name}** (`{newRole.id}`) was edited.
              Changes:{differenceString}
            color: 0xffb347 #pastel orange

        MESSAGE_EDIT:
          embed:
            description: |-
              :pencil: **[Message edited](https://discord.com/channels/{after.guild_id}/{channel.id}/{after.id})** by {userMention(user)} in <#{channel.id}>
              **Before:**{if(gt(strlen(messageSummary(before)), 1850), concat(slice(messageSummary(before), 0, 1850), " [...]```"), messageSummary(before))}
              **After:**{if(gt(strlen(messageSummary(after)), 1850), concat(slice(messageSummary(after), 0, 1850), " [...]```"), messageSummary(after))}
            color: 0xffb347 #pastel orange
            thumbnail:
              url: "{user.avatarURL}"

        MESSAGE_DELETE:
          embed:
            description: |-
              <:trash_can:907937790132645909> **Message deleted** by {if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} in <#{channel.id}>
              **Message Posted:** {concat("<t:", round(div(message.data.timestamp, 1000), 0), ":F>")}

              {if(gt(strlen(messageSummary(message)), 3700), concat(slice(messageSummary(message), 0, 3700), " [...]```"), messageSummary(message))}
            color: 0xff6666 #pastel red
            thumbnail:
              url: "{user.avatarURL}"

        MESSAGE_DELETE_BULK:
          embed:
            description: |-
              <:trash_can:907937790132645909> **[{count} Messages deleted]({archiveUrl})** by {authorIds} in <#{channel.id}>
            color: 0xff6666 #pastel red
            thumbnail:
              url: "{user.avatarURL}"

        MESSAGE_DELETE_BARE:
          embed:
            description: |-
              <:trash_can:907937790132645909> **Message deleted** `{message.id}` in <#{channel.id}> (no more info available)
            color: 0xff6666 #pastel red

        MESSAGE_DELETE_AUTO:
          embed:
            description: |-
              <:trash_can:907937790132645909> **Message Auto Delete** `{message.id}`
              by <@{user.id}> in <#{channel.id}>
              {if(gt(strlen(messageSummary(message)), 2040), concat(slice(messageSummary(message), 0, 2040), " [...]```"), messageSummary(message))}
            color: 0xff6666 #pastel red
            thumbnail:
              url: "{user.avatarURL}"

        CLEAN:
          embed:
            description: |-
              :soap: **[{count} Messages cleaned]({archiveUrl})** by {userMention(mod)} in <#{channel.id}>
            color: 0xff6666 #pastel red
            thumbnail:
              url: "{mod.avatarURL}"

        VOICE_CHANNEL_JOIN:
          embed:
            description: |-
              <:vc_connect:907774222728826981> **Voice connect** by {if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} in <#{channel.id}>
            color: 0x77dd77 #pastel green
            thumbnail:
              url: "{member.avatarURL}"

        VOICE_CHANNEL_MOVE:
          embed:
            description: |-
              <:vc_move:907774208795361300> **Voice move** <#{oldChannel.id}> to <#{newChannel.id}> by {userMention(member)}
            color: 0xffb347 #pastel orange
            thumbnail:
              url: "{member.avatarURL}"

        VOICE_CHANNEL_FORCE_MOVE:
          embed:
            description: |-
              <:vc_move:907774208795361300> **Voice force move** {if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} moved by {userMention(mod)}
              <#{oldChannel.id}> to <#{newChannel.id}>

        VOICE_CHANNEL_LEAVE:
          embed:
            description: |-
              <:vc_disconnect:907774196891926608> **Voice disconnect** by {if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} in <#{channel.id}>
            color: 0xff6666 #pastel red
            thumbnail:
              url: "{member.avatarURL}"

        VOICE_CHANNEL_FORCE_DISCONNECT:
          embed:
            description: |-
              <:vc_disconnect:907774196891926608> **Voice force disconnect**
              for {if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} from <#{oldChannel.id}> by {userMention(mod)}
            color: 0xff6666 #pastel red
            thumbnail:
              url: "{member.avatarURL}"

        MESSAGE_SPAM_DETECTED:
          embed:
            description: |-
              <:red_circle:907956085707657296> {if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} **spam detected** in {channelMention(channel)}: {description} (more than {limit} in {interval}s)
              {archiveUrl}

        OTHER_SPAM_DETECTED:
          embed:
            description: |-
              <:red_circle:907956085707657296> {if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} **spam detected**: {description} (more than {limit} in {interval}s)

        SCHEDULED_MESSAGE:
          embed:
            description: |-
              ⏰ {userMention(author)} scheduled a message to be posted to
              {channelMention(channel)} on {datetime}
            color: 0xffb347 #pastel orange

        SCHEDULED_REPEATED_MESSAGE:
          embed:
            description: |-
              ⏰ {userMention(author)} scheduled a message to be posted to
              {channelMention(channel)} on {datetime}, repeated {repeatDetails}
            color: 0xffb347 #pastel orange

        REPEATED_MESSAGE:
          embed:
            description: |-
              ⏰ {userMention(author)} scheduled a message to be posted to
              {channelMention(channel)} {repeatDetails}
            color: 0xffb347 #pastel orange

        POSTED_SCHEDULED_MESSAGE:
          embed:
            description: |-
              Posted scheduled message (`{messageId}`) to {channelMention(channel)} as scheduled by {userMention(author)}
            color: 0xffb347 #pastel orange

        AUTOMOD_ACTION:
          embed:
            description: |-
              <a:search:910124092118663209> **Automod Action** {if(member, userMention(member), if(user, userMention(user), if(userId, concat("<@!", userId, ">"), "Unknown")))} triggered
              **Rule**: `{rule}`
              **Actions**: [{actionsTaken}]
              **Match**: {matchSummary}
            color: 0xffb347 #pastel orange
            thumbnail:
              url: "{user.avatarURL}"

        SET_ANTIRAID_USER:
          embed:
            description: |-
              <:warn:907937810735067176> **Anti-Raid**
              Antiraid level: **{level}**
            color: 0xffb347 #pastel orange
            thumbnail:
              url: "{user.avatarURL}"

        SET_ANTIRAID_AUTO:
          embed:
            description: |-
              <:warn:907937810735067176> **Auto Anti-Raid**
              Antiraid level: **{level}**
            color: 0xffb347 #pastel orange
```

</details>

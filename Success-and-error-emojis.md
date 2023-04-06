> ⚠️ Success and error emojis are currently disabled.

You can replace the normal success and error emojis with your own custom ones, to match your server's theme.

## Normal emojis
Here is an example with 👌 as the success emoji, and ❌ as the error emoji, replacing the `zep_check` emoji as the success emoji and ⚠️ as the error emoji.

```yaml
success_emoji: ":ok_hand:"
error_emoji: ":x:"
```
So instead of this:

![image](https://user-images.githubusercontent.com/81395961/230251582-1df9efec-e1c1-4b91-97ef-9afa415e7daa.png)

It would show something like this:

![image](https://user-images.githubusercontent.com/81395961/230252044-0d33e1d2-b358-4351-97a4-e23bf47a8f81.png)

It also works with custom emojis, for example:

```yaml
success_emoji: "<zep_check:01910290939209>"
error_emoji: "<zep_check:923829382993291029829>
```
> ⚠️ Do not copy/paste this into your config, replace the <zep_check:01089102910> with your custom emoji and so on.

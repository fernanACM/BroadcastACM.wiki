## Language section
* You can edit the plugin messages and titles to your preferred language
> Remember that [here](https://github.com/fernanACM/BroadcastACM/blob/PM5/resources/messages.yml) you can also use ["keys"](https://github.com/fernanACM/BroadcastACM/blob/dd2d2507e905bdbc514914869ee66e656cc3d694/src/fernanACM/BroadcastACM/utils/PluginUtils.php#L69C14-L69C15) for translations.

* Translation settings
```Message translation example:```
```yml
# Titles
BroadcastDiscord:
  title: "&l&9BroadcastACM&c DISCORD"
  content: "Write an ad in this box and press 'send'"
  title-input: "&eTitle for the discord message:"
  content-input: "&eContent for the discord message:"
  author-input: "&eName of the author of the message:"
# Messages
Messages:
  error-line: "{RED}Complete the message to make your announcement."
  no-permission: "{RED}You do not have permissions to run this command."
  no-url: "{RED}There is no url of a WebHook presented in broadcast.yml"
  sent-successfully: "{GREEN}The message has been sent successfully!"
```
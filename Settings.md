## This is the configuration section
* Here you can have more information while configuring the plugin

> This this is found [here](https://github.com/fernanACM/BroadcastACM/blob/PM5/resources/broadcast.yml)
* Prefix
> Use '&' as a replacement for '§'
```yml
# PREFIX
Prefix: "&l&f[&6BroadcastACM&f]&7»&r "
```
* Broadcast
> Turn in-game broadcast on or off
```yml
# Use "true" or "false" to enable/disable broadcast
Broadcast: true
```
* Broadcast delay
> It is the time it will take to emit a message the broadcast
```yml
# The message production delay, default is '300' => 300 seconds
Broadcast-delay: 300
```
* Sounds
> By transmitting a broadcast message, everyone will be able to listen. You can activate and deactivate this option
```yml
BroadcastMode:
  # Sound list:
  # https://www.digminecraft.com/lists/sound_list_pe.php
  soundName: "random.pop2"
  # Use "true" or "false" to enable/disable this option
  sound: true
```
* Discord:
> Steps so that the discord mode can work in broadcast. This is important if you want to issue a warning from the game.
```yml
Discord:
  # Here is the Discord webhook URL:
  url: ""
  # Webhook name:
  userName: "BroadcastACM"
  # Webhook avatar:
  avatarURL: "https://i.imgur.com/PAwhnh8.png"
  # Color: https://gist.github.com/thomasbnt/b6f455e2c7d743b796917fa3c205f812
  color: "16776960"
  # Discord broadcast
  Broadcast:
    # Use "true" or "false" to enable/disable this option
    enabled: false
    # Title for broadcast
    title: "BroadcastACM"
```
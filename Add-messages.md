## If you want to add more messages, you can add it as follows:

* Your [config.yml]() for the game
```yml
Messages:
  - "&eHey &a{PLAYER}&e, thanks for using BroadcastACM"
  - "&bHello world!"
```

> You can use ["keys"]() to facilitate configuration/customization in the messages you want to send.
```yml
# =======(KEYS)=======
# & => §
# {LINE} => "\n"
# {PLAYER} => Player's name
# {PING} => Player ping
# {ONLINE} => Connected players
# {MAX_ONLINE} => Player slots
# {WORLD_NAME} => World name
# {TPS} => Server heartbeat
```
> In discord mode, you can also add messages, with the only exception that you won't be able to use "keys"

* Your [config.yml]() for discord
```yml
Discord:
  Broadcast:
    messages:
      - "Hey, thanks for using BroadcastACM"
      - "Visit my discord server: https://discord.gg/YyE9XFckqb"
      - "Don't forget to check my github: https://github.com/fernanACM/"
      - "Hi! Are you new to BroadcastACM? Check the WIKI of the plugin: https://github.com/fernanACM/BroadcastACM/wiki"
```


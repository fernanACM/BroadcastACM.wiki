## This is a section for developers, if you want to use the plugin 'API'

* [BroadcastManager](https://github.com/fernanACM/BroadcastACM/blob/PM5/src/fernanACM/BroadcastACM/manager/BroadcastManager.php)

> Example function sendMessage():
```php
# Pocketmine
use pocketmine\event\player\PlayerJoinEvent;
# My files
use fernanACM\BroadcastACM\BroadcastACM; // OPTION 2
use fernanACM\BroadcastACM\manager\BroadcastManager; // OPTION 1

# OPTION 1
public function onJoin(PlayerJoinEvent $event): void{
        BroadcastManager::getInstance()->sendMessage($event->getPlayer(), "Hello, {$event->getPlayer()->getName()}");
}
# OPTION 2
public function onJoin(PlayerJoinEvent $event): void{
        BroadcastACM::getInstance()->getBroadcastManager()->sendMessage($event->getPlayer(), "Hello, {$event->getPlayer()->getName()}");
}
```

> Example function sendTitle():
```php
# Pocketmine
use pocketmine\event\player\PlayerJoinEvent;
# My files
use fernanACM\BroadcastACM\BroadcastACM; // OPTION 2
use fernanACM\BroadcastACM\manager\BroadcastManager; // OPTION 1

# OPTION 1
public function onJoin(PlayerJoinEvent $event): void{
        BroadcastManager::getInstance()->sendTitle($event->getPlayer(), "Hello, {$event->getPlayer()->getName()}", "welcome");
}
# OPTION 2
public function onJoin(PlayerJoinEvent $event): void{
        BroadcastACM::getInstance()->getBroadcastManager()->sendTitle($event->getPlayer(), "Hello, {$event->getPlayer()->getName()}", "welcome");
}
```

> Example function sendTip():
```php
# Pocketmine
use pocketmine\event\player\PlayerJoinEvent;
# My files
use fernanACM\BroadcastACM\BroadcastACM; // OPTION 2
use fernanACM\BroadcastACM\manager\BroadcastManager; // OPTION 1

# OPTION 1
public function onJoin(PlayerJoinEvent $event): void{
        BroadcastManager::getInstance()->sendTip($event->getPlayer(), "Hello, {$event->getPlayer()->getName()}");
}
# OPTION 2
public function onJoin(PlayerJoinEvent $event): void{
        BroadcastACM::getInstance()->getBroadcastManager()->sendTip($event->getPlayer(), "Hello, {$event->getPlayer()->getName()}");
}
```

> Example function sendPopup():
```php
# Pocketmine
use pocketmine\event\player\PlayerJoinEvent;
# My files
use fernanACM\BroadcastACM\BroadcastACM; // OPTION 2
use fernanACM\BroadcastACM\manager\BroadcastManager; // OPTION 1

# OPTION 1
public function onJoin(PlayerJoinEvent $event): void{
        BroadcastManager::getInstance()->sendPopup($event->getPlayer(), "Hello, {$event->getPlayer()->getName()}");
}
# OPTION 2
public function onJoin(PlayerJoinEvent $event): void{
        BroadcastACM::getInstance()->getBroadcastManager()->sendPopup($event->getPlayer(), "Hello, {$event->getPlayer()->getName()}");
}
```

> Example function sendActionBar():
```php
# Pocketmine
use pocketmine\event\player\PlayerJoinEvent;
# My files
use fernanACM\BroadcastACM\BroadcastACM; // OPTION 2
use fernanACM\BroadcastACM\manager\BroadcastManager; // OPTION 1

# OPTION 1
public function onJoin(PlayerJoinEvent $event): void{
        BroadcastManager::getInstance()->sendActionBar($event->getPlayer(), "Hello, {$event->getPlayer()->getName()}");
}
# OPTION 2
public function onJoin(PlayerJoinEvent $event): void{
        BroadcastACM::getInstance()->getBroadcastManager()->sendActionBar($event->getPlayer(), "Hello, {$event->getPlayer()->getName()}");
}
```

> Example function sendToast():
```php
# Pocketmine
use pocketmine\event\player\PlayerJoinEvent;
# My files
use fernanACM\BroadcastACM\BroadcastACM; // OPTION 2
use fernanACM\BroadcastACM\manager\BroadcastManager; // OPTION 1

# OPTION 1
public function onJoin(PlayerJoinEvent $event): void{
        BroadcastManager::getInstance()->sendToast($event->getPlayer(), "Hello, {$event->getPlayer()->getName()}", "Welcome -_O");
}
# OPTION 2
public function onJoin(PlayerJoinEvent $event): void{
        BroadcastACM::getInstance()->getBroadcastManager()->sendToast($event->getPlayer(), "Hello, {$event->getPlayer()->getName()}", "Welcome -_O");
}
```

> Example function sendDiscord():
```php
# Pocketmine
use pocketmine\event\player\PlayerJoinEvent;
# My files
use fernanACM\BroadcastACM\BroadcastACM; // OPTION 2
use fernanACM\BroadcastACM\manager\BroadcastManager; // OPTION 1

# OPTION 1
public function onJoin(PlayerJoinEvent $event): void{
        BroadcastManager::getInstance()->sendDiscord($event->getPlayer(), "Title: Hello", "Welcome :D", $event->getPlayer()->getName());
}
# OPTION 2
public function onJoin(PlayerJoinEvent $event): void{
        BroadcastACM::getInstance()->getBroadcastManager()->sendDiscord($event->getPlayer(), "Title: Hello", "Welcome :D", $event->getPlayer()->getName());
}
```
## This is a section for developers, if you want to use the plugin 'API'

* [BroadcastManager](https://github.com/fernanACM/BroadcastACM/blob/PM5/src/fernanACM/BroadcastACM/manager/BroadcastManager.php)
> Example function sendMessage():
```php
# Pocketmine
use pocketmine\event\player\PlayerJoinEvent;
# My files
use fernanACM\BroadcastACM\manager\BroadcastManager;

# OPTION 1
public function onJoin(PlayerJoinEvent $event): void{
        BroadcastManager::getInstance()->sendMessage($event->getPlayer(), "Hello, {$event->getPlayer()->getName()}");
}
# OPTION 2
public function onJoin(PlayerJoinEvent $event): void{
        \fernanACM\BroadcastACM\BroadcastACM::getInstance()->getBroadcastManager()->sendMessage($event->getPlayer(), "Hello, {$event->getPlayer()->getName()}");
}
```

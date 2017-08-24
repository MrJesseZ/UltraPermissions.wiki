![](https://proxy.spigotmc.org/83a5b75861c437d7b7e56d95e5cc7aa71a34cfad?url=http%3A%2F%2Ftechmods.de%2Fultrapermissions%2Fdefault%2Fheader.png)

## Buggs we know off

### Plugin Detecting

> * If plugins aren't detecting the permissions you need to set the **injection mode** to _FALSE_
> **From:**
> ![](http://i.imgur.com/IMOCZd4.png) 
> **To:**
> ![](http://i.imgur.com/7OVcxgw.png)

### SuperAdmin Key

When you try to get the SuperAdmin Permission to use /uperms you need to know this bugg.

When you talk in color like &1 &a &c &6 or any other color and you place the key in the chat you will see that the Key will shown up in the chat in that color and will not be detected by UltraPermission. This is because of the color code, UltraPermission is detecting that and it makes the key 2 or more letter or symbols longer then the key need to be.

How to solf this, Disable any kind of chat color plugin for the moment to activate your SuperAdmin Permission.

### ScoreBoard

If your using a Scoreboard plugin like **[FeatherBoard](https://www.spigotmc.org/resources/featherboard.2691/), [CTSNC](https://www.spigotmc.org/resources/ctsnc-%E2%98%85-animated-scoreboard-and-tablist-nametag-chat-%E2%98%85-protocol-hack-1-8-1-11.10714/), [Scoreboard](https://www.spigotmc.org/resources/scoreboard.14754/) or something else** you need to `disable the nametag feature` otherwise the scoreboard will not shown up.
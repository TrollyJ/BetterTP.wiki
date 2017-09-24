# BetterTP 1.00 Wiki
Welcome to the BetterTP wiki!
This is Spigot plugin, tested on versions 1.11 ,1.10, 1.9, 1.8 for now.
You can download this plugin from https://dev.bukkit.org/projects/bettertp-v0-7 or https://www.spigotmc.org/resources/bettertp-v0-7.46355/ (newer version usually).
It saves as much memory as it is possible. Also some improvements are possible.

## Commands and their usage:
* /btp <player or coordinates> - Teleports you to player or coordinates.
![](https://dl.dropboxusercontent.com/s/hk7hjg949o868r1/2017-08-30_11.51.12.png?dl=0)
* /btpa <player> - Sends teleport request to player.
![](https://dl.dropboxusercontent.com/s/38gp9zpv93i4tql/2017-08-30_11.52.20.png?dl=0)
* /btpaccept <player> - Accepts the teleport request from specified player
![](https://dl.dropboxusercontent.com/s/s4nl1xkr2tu2axu/2017-08-30_11.52.43.png?dl=0)
* /btpdeny <player> - Denies the teleport request from specified player.
![](https://dl.dropboxusercontent.com/s/8a0wytawau8dwuq/2017-08-30_11.54.38.png?dl=0)
* /btprandom - Teleports you randomly in square big 10000 blocks.
![](https://dl.dropboxusercontent.com/s/6m0nv9axusrqkyq/2017-08-30_11.53.47.png?dl=0)
![](https://dl.dropboxusercontent.com/s/yzo8v3gmn1rlh13/2017-08-30_11.57.47.png?dl=0)
* /back - Teleports you to place form which you have teleported last.
* /bsetwp <commandToSet> <true||false> - Allows or forbids a command in world in which command sender is (further as current world).
* /btphere <player to teleport to your location> - Teleports player to you.
## Permissions:
![](https://dl.dropboxusercontent.com/s/93qxr4c3k42yefx/2017-08-30_14.26.58.png?dl=0)

* bettertp.* - Allows usage of all commands and permissions, it is set by default to OP.
* bettertp.request - Parental permission of permissions:
                   * bettertp.btpa
                   * bettertp.btpaccept
                   * bettertp.btpdeny
* bettertp.teleport - Allows command /btp.
* bettertp.btprequest - Allows comands /btpa, /btpaccept, /btpdeny
* bettertp.btpa - Allows command /btpa.
* bettertp.btpaccept - Allows command /btpaccept.
* bettertp.btpdeny - Allows command /btpdeny.
* bettertp.random - Allows command /btprandom.
* bettertp.back - Allows command /back.
* bettertp.setperm - Allows command /bsetwp.
* bettertp.bypass - Allows to bypass world permissions.
* bettertp.tphere - Allows command /btphere.
* bettertp.homeperm - Allows commands /bsethome, /bdelhome, /bhome.
* bettertp.sethome - Allows command /bsethome.
* bettertp.delhome - Allows command /bdelhome.
* bettertp.home - Allows command /bhome.

You can also change world permissions manually in BetterTP folder, i do not recommend editing in notepad from Microsoft.
Edit it in Notepad++. When you mess it up just remove BetterTP folder and start server again or reload server.

## Setting world permissions
To set world permissions use command /bsetwp, it allows or forbids command in current world.
Commands to allow or to forbid write without slash!
### Full example
* /bsetwp btp false - This will forbid command /btp in current world.
* /bsetwp btpa true - This will allow command /btpa in current world.

And it is done now.
## Config.yml
### In game setting
You can set world permissions in game by using /bsetwp command.
### In file setting

**Default Example** 

worldpermissions:  
....world:  
........btp: true  
........btpa: true  
........btpaccept: true  
........btpdeny: true  
........btprandom: true  
........btphere: true  
........bsethome: true  
........bdelhome: true  
........bhome: true  
........back: true  
....world_nether:  
........btp: true  
........btpa: true  
........btpaccept: true  
........btpdeny: true  
........btprandom: true  
........btphere: true  
........bsethome: true  
........bdelhome: true  
........bhome: true  
........back: true  
....world_the_end:  
........btp: true  
........btpa: true  
........btpaccept: true  
........btpdeny: true  
........btprandom: true  
........btphere: true  
........bsethome: true   
........bdelhome: true  
........bhome: true  
........back: true  
removelagstime: 10 

Dots are blank spaces!
You can set world permissions here for each world.
Period after which the back locations will be removed is "removelagstime".
**It must be integer!** Time is expressed in seconds!
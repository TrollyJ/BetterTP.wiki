# BetterTP 0.92 Wiki
Welcome to the BetterTP wiki!
This is Spigot plugin, tested on versions 1.10, 1.9, 1.8 for now.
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
* /btpallow <command> - Allows command in world in which command sender is.
![](https://dl.dropboxusercontent.com/s/az9ee5kyzgrzbm5/2017-08-30_12.00.12.png?dl=0)
![](https://dl.dropboxusercontent.com/s/yb7oibc1lipx9z2/2017-08-30_12.00.23.png?dl=0)
* /btpallow confirm - Confirms allowed command and saves it to world permission file,
                    without this confirmation world permssions will not be saved and
                    it will not work.
* /btphere <player to teleport to your location> - Teleports player to you.
## Permissions:
![](https://dl.dropboxusercontent.com/s/93qxr4c3k42yefx/2017-08-30_14.26.58.png?dl=0)

* bettertp.* - Allows usage of all commands and permissions, it is set by default to OP.
* bettertp.request - Parental permission of permissions:
                   * bettertp.btpa
                   * bettertp.btpaccept
                   * bettertp.btpdeny
* bettertp.btp - Allows command /btp.
* bettertp.btpa - Allows command /btpa.
* bettertp.btpaccept - Allows command /btpaccept.
* bettertp.btpdeny - Allows command /btpdeny.
* bettertp.btprandom - Allows command /btprandom.
* bettertp.back - Allows command /back.
* bettertp.setperm - Allows command /btpallow.
* bettertp.bypass - Allows to bypass world permissions.
* bettertp.tphere - Allows command /btphere.

You can also change world permissions manually in BetterTP folder, i do not recommend editing in notepad from Microsoft.
Edit it in Notepad++. When you mess it up just remove BetterTP folder and start server again or reload server.

## Setting world permissions
To set world permissions use command /btpallow confirm, this will allow setted commands in world in which the player is.
To set the commands use command /btpallow and command without slash. Exaple: /btpallow btp
### Full example
You want to set world permissions (allowed commands will be /btpa, /btpaccept, /btpdeny, /btprandom) in "world". Go to "world". Type: 
* /btpallow btpa,
![](https://dl.dropboxusercontent.com/s/ys9hwznoiwyz098/2017-08-30_14.29.34.png?dl=0)
* /btpallow btpaccept, 
![](https://dl.dropboxusercontent.com/s/e1wwtib0pczat66/2017-08-30_14.29.44.png?dl=0)
* /btpallow btpdeny, 
![](https://dl.dropboxusercontent.com/s/5o4us5oj2ypqxso/2017-08-30_14.29.54.png?dl=0)
* /btpallow btprandom 
![](https://dl.dropboxusercontent.com/s/t2duq3k8xrroate/2017-08-30_14.30.11.png?dl=0)
![](https://dl.dropboxusercontent.com/s/xq7c2sp7yby6j4h/2017-08-30_14.30.22.png?dl=0)
and then confirm it: 
* /btpallow confirm
![](https://dl.dropboxusercontent.com/s/t1fgjtxaj6fiyae/2017-08-30_14.30.34.png?dl=0)

And it is done now.
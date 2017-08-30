# BetterTP Wiki
Welcome to the BetterTP wiki!
This is Spigot plugin, tested on versions 1.10, 1.9, 1.8 for now.
You can download this plugin from https://dev.bukkit.org/projects/bettertp-v0-7 or https://www.spigotmc.org/resources/bettertp-v0-7.46355/.
It saves as much memory as it is possible. Also some improvements are possible.

![](https://photos-1.dropbox.com/t/2/AAD9EO5myKwRTwwfeu9Oqn7ljLddvfml825jchG2mX7Lgw/12/541237544/png/32x32/1/_/1/2/2017-08-30_11.51.12.png/EKThrKoEGOIaIAIoAg/lYQhogakCvG1LLhd-jlhNer8jYiQ5q3ma8ULZFOyv-s?size=32x32&size_mode=5)

## Commands and their usage:
* /btp <player or coordinates> - Teleports you to player or coordinates.
* /btpa <player> - Sends teleport request to player.
* /btpaccept <player> - Accepts the teleport request from specified player.
* /btpdeny <player> - Denies the teleport request from specified player.
* /btprandom - Teleports you randomly in square big 10000 blocks.
* /back - Teleports you to place form which you have teleported last.
* /btpallow <command> - Allows command in world in which command sender is.
* /btpallow confirm - Confirms allowed command and saves it to world permission file,
                    without this confirmation world permssions will not be saved and
                    it will not work.
## Permissions:
* bettertp.* - Allows usage of all commands, it is set by default to OP.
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

You can also change world permissions manually in BetterTP folder, i do not recommend editing in notepad from Microsoft.
Edit it in Notepad++. When you mess it up just remove BetterTP folder and start server again or reload server.

## Setting world permissions
To set world permissions use command /btpallow confirm, this will allow setted commands in world in which the player is.
To set the commands use command /btpallow and command without slash. Exaple: /btpallow btp
### Full example
You want to set world permissions (allowed commands will be /btpa, /btpaccept, /btpdeny, /btprandom) in "world". Go to "world". Type: 
* /btpallow btpa, 
* /btpallow btpaccept, 
* /btpallow btpdeny, 
* /btpallow btprandom 
and then confirm it: 
* /btpallow confirm

And it is done now. You can't bypass the world permissions even when you are op for now. This feature will be added.
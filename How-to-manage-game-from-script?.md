All of game data contains at 'game' table.
Here we have:

game.localization -- table of localization of current language of user.

game.screen -- contains all GUI objects and its parameters. They are in such order that is visible. Like lays, first lay second. Like that you can manage on certain object: game.screen[1].

game.storage -- contaions information about files what game have.

game.scripts -- contaions information about scripts what game have.

scriptpath -- path of game. Like to say execute we write: "system.execute(scriptpath..'/Scripts/Sript.lua')"

Dont forget to call draw() function after changing somthing what associated with the screen object. Its will update screen. Its not good solution i know, but its enought for now.
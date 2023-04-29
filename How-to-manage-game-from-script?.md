All of game data contains at 'game' table.
Here we have:

game.localization -- table of localization of current language of user.

game.screen -- contains all GUI objects and its parameters. They are in such order that is visible. Like lays, first lay second. Like that you can manage on certain object: game.screen[1].

game.storage -- contaions information about files what game have.

game.scripts -- contaions information about scripts what game have.

gamepath -- path of game. Like to say execute we write: "system.execute(gamepath..'/Scripts/Sript.lua')"

When script calls, first arg will be index of our object (who called script) in game.screen table.

Dont forget to call draw() function after changing something what associated with the screen object.
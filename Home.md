Welcome to the Mayor McMott wiki! For information about the various games that come with Mayor McMott, as well as their respective game commands, check the individual game pages in the sidebar. Below is a list of commands that aren't tied to any specific game.

# Game-Starting Commands

## !start
Syntax: The first argument is always the name of the game you want to start. Any additional arguments the game supports go after the game name. The list of players always comes at the end of the command. 
* You should @ every person who will be playing the game, but you don't need to @ yourself. The person running the command will always be included as the first person in the player list, regardless of whether they @ themselves. For some games this doesn't matter, but for team games, you generally pick teams by alternating (eg, @Red_Team_P1 @Blue_Team_P1 @Red_Team_P2 @Blue_Team_P2...). In these instances, it's helpful to @ yourself first, so you don't get confused.
* For games that have one person in a special role, if the person with the role is public knowledge, it will generally be the person who does the command. For instance, Trickipedia has one player be the host, and Werewords has one player be the Mayor; in both cases, the person who runs the command is the one who gets that role.

## !vc
* This does the same thing as !start, but it gets the player list from the voice channel you're in. You don't need to @ anyone.
* This command puts the player list in an arbitrary order, which will be the same every time. For most games this doesn't matter, but for team games, it means you'll get the same teams every time. If you want to randomize the teams, use !vcr.

## !vcr
* This does the same thing as !vc, but it puts the player list in a random order first. For team games, this means that the teams will be random each time.

# Info Commands

## !games
* Print the list of plugins currently loaded (ie, the list of games that the bot can run).
* This skips games with a description of "TODO", since they're assumed to be unfinished.

## !list
* Print the list of currently running games.

## !info
Syntax: !info <game_name>
* Print a description and rules for the specified game.

# Misc Commands

## !hiddenharry
Syntax: !hiddenharry <@person_1> <@person_2> ... <@person_n>
* Organizes a Secret Santa for the people you @. The people will be arranged in a random order, and everybody will be DMed the name of the next person on in the order.

## !vcc
* Chose a random person in the voice channel you're connected to and ping them.

## !reload
Syntax: !reload all / !reload <name_of_game>
* Reload the plugin file for the chosen game. Alternatively, you can reload every game. Reloading a game will cause all running instances of that game to be exited.
* Note: by default, anyone can run this command! If you want to limit it to specific user(s), set their ids for DEBUG_ALLOWED_USERS in MayorMcMott.lua

## !debug
Syntax: !debug
* Runs whatever code is present in Debug.lua
* Note: by default, anyone can run this command! If you want to limit it to specific user(s), set their ids for DEBUG_ALLOWED_USERS in MayorMcMott.lua

## !setchannel
Syntax: !setchannel <channel_id>
* Sets the channel used by !echo
* Note: by default, anyone can run this command! If you want to limit it to specific user(s), set their ids for ECHO_ALLOWED_USERS in MayorMcMott.lua

## !echo
Syntax: !echo <message>
* Posts the message in the channel specified by !setchannel
* Note: by default, anyone can run this command! If you want to limit it to specific user(s), set their ids for ECHO_ALLOWED_USERS in MayorMcMott.lua
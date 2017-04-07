Input from the Player's socket are interpreted via the handlers stored in [handlers.lua](/DeltaF1/Lua-MUD/blob/master/handlers.lua), which represent various states the user can be in. Before adding a new handler, consider whether a [[menu|Menus]] would fit the use case. A list of the current handlers and their purposes follows

## Chat `chat`
The main state that the player will be in most of the time, this is the state that handles verb usage.

## Login1 `login1`
Asks the user upon first connecting to enter their username, or to create a new character

## Login2 `login2`
Password input.

## Menu `menu`
Handles menu interaction, as defined by the players `menu` attribute. More of a launching off point for the menu object than anything else.
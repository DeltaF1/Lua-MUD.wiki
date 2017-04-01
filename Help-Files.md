Helpfiles are stored in `/helpfiles`, and are in plaintext format. The first line must be the name of the verb in question, then each subsequent line represents the text to be displayed via the [[help]] command.

## Format

1. Description of the command
A short description of the purpose and effect of the command. Additional usage instructions may be put in the description, but note that usage should be defined in the Syntax and Example sections.
2. Syntax

Follows the following argument formats

| symbol     | meaning                    |
|------------|----------------------------|
| command    | The command to be executed |
| \<argument\> | A required argument        | 
| (argument) | An optional argument       | 

3. Aliases
List any aliases the command may have.
4. Example
Show examples of usage. Using the {curly brace} syntax, it is possible to insert string attributes of the player calling the help command.

These 4 sections should be combined as in this example
````
look
Describes the given object, or the current room if left blank

Syntax
look 
look <object>

Aliases
examine ex x

Example
look
yields "{room.desc}"

look vase
yields "An ornate vase, inlaid with gold filigree. The hieroglyphics depict a bathing scene" 
````
[look.txt](/Deltaf1/Lua-MUD/blob/master/helpfiles/look.txt)

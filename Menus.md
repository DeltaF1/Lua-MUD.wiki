Menus are mini states designed to serve a specific purpose, with a limited range of inputs. The prompt and accepted inputs are defined in the menu object. The player's `setMenu` method takes in an unpacked menu table and creates a `menu` function to be called by the menu [[handler|Handlers]]. This function takes the user's input and applies pattern matching to test for acceptable inputs. Each pattern in the accepted input patterns table below has a `^` prepended when matching occurs, to ensure the input string is matched from the beginning.

## Format
````lua
menu = {
    "prompt",
    function(player, text_input, accepted_index) end,
    {"accepted input patterns"}
}
````

The function inside of the menu is passed the player object, the text entered at the prompt, and the index of the accepted patterns table that was entered. For example, if the accepted input table is `{"y", "n"}` and the user inputs `"y"`, the index will be `1`.
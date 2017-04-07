This document serves as a style guide for the lua code in this project. Inconsistencies should be modified to fit this style guide unless there exists historical precedent for that convention. For any cases not covered by this guide, always tend towards internal consistency. If the proper style for that situation is still unclear, refer to the [Lua style guide](http://lua-users.org/wiki/LuaStyleGuide).

## Indentation
Indentation should be tabbed.

## Comments
One line comments should be of the form
````lua
-- comment
````

Multiline comments should be of the form
````lua
--[[
comments go here
]]--
````

## If statements
If statements should contain all conditions on one line, unless doing so would decrease readiblity. This is up to the discretion of the coder. In general the following format should be used.
````lua
if condition then
    statements
end
````

## Tables
Tables should be written on multiple lines, unless they represent an array. Key-value pairs should be in the following format
````lua
-- Table
t = {
    key1 = value1,
    key2 = value2
}

-- Array
a = {item1, "item2", 3}
````

## Functions
Functions and method names should be [lower camelCased](https://en.wikipedia.org/wiki/Camel_case). (Exception: [[user modifiable functions|do_functions]] should be [snake_cased](https://en.wikipedia.org/wiki/Snake_case).

Function definitions should be in the form
````lua
function someFunction(arg1, arg2, arg3)
    return value
end
````

Methods should be of the form
````lua
Class.someMethod = function(arg1, arg2, arg3)
    return value
end
````
## Classes
Class names should be [upper CamelCased](https://en.wikipedia.org/wiki/Camel_case).
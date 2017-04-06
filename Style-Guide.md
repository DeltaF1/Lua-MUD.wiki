This document serves as a style guide for the lua code in this project. Inconsistencies should be modified to fit this style guide unless there exists historical precedent for that convention.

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
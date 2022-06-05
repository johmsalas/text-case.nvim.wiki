Converts given objects, it might require more key presses than the quick conversion but allows to control the specific target. 
<sub>Repeatable using `.`</sub>

## Selected text in visual mode

In visual mode, the keybinding is {[prefix](https://github.com/johmsalas/text-case.nvim/wiki/Setup#customize-prefix)}{[case key](https://github.com/johmsalas/text-case.nvim/wiki/String-Case-functions)}, ie: `gau`

## Convert Vim objects

To start the operator the keybinding is {[prefix](https://github.com/johmsalas/text-case.nvim/wiki/Setup#customize-prefix)}o{uppercased [case key](https://github.com/johmsalas/text-case.nvim/wiki/String-Case-functions)}, ie: `gaou`. Notice the character `o` between the prefix and the case key, that's what indicates it should be in pending mode after the operator is pressed.

Once the operator is started, specify the object or movement. For example `gaoc$` transforms to camelCase from the cursor position to the end of line, while `gaopaw` converts `a word` to PascalCase
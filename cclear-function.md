### What Is

The cclear function clear the terminal, similar to `clear` function of shell script.

You can optionally add a background color to clear, then, the terminal will be filled with that color.

### Usage

`cclear({background})`

> * {arg} = Optional Argument

### Examples

Clear the screen:

`cclear()`

Clear the screen and fill the background with blue color

`cclean("blue")`

### Information

cclean will use that background color until you clean again the background, use [cprint](https://github.com/drhoome/cprint/wiki/cprint-function)/[cprintln](https://github.com/drhoome/cprint/wiki/cprintln-function) function or reset colors/decoration using [creset](https://github.com/drhoome/cprint/wiki/creset-function) function.
### What Is

The alternative of [cprint](https://github.com/drhoome/cprint/wiki/cprint-function) function, print coloured text with the difference that adds a newline at the end of the sentence.

It can print coloured text using [predefined tags](https://github.com/drhoome/cprint/wiki/tags).

You can optionally set a [background color](https://github.com/drhoome/cprint/wiki/background-colors) for your text.

### Usage

`cprintln([text/tags],(background))`

> * [arg] = Obrigatory Argument
> * (arg) = Optional Argument

### Examples

_Hello world_ Text yellow and green:

`cprintln("<yellow>Hello <green>World")`

_Hello World_ Text bold, yellow and green with blue background:

`cprintln("<bold><yellow>Hello <green>World","blue")`

Simple _Hello World_, no colors or anything:

`cprintln("Hello World")`

### Information

* cprint return the terminal to the default state before continuing the application, so, you can print anything else with python normal print or use applications output normally without interference from cprint.
* cprint does not add a new line to the end of the sentence, you can solve this by using the cprintln function.
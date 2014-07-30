### What Is

Is the main function of cprint, it can print coloured text using [predefined tags](https://github.com/drhoome/cprint/wiki/tags).

You can optionally set a [background color](https://github.com/drhoome/cprint/wiki/background-colors) for your text.

### Usage

`cprint([text/tags],{background})`

> * [arg] = Obrigatory Argument
> * {arg} = Optional Argument

### Examples

_Hello world_ Text yellow and green:

`cprint("<yellow>Hello <green>World")`

_Hello World_ Text bold, yellow and green with blue background:

`cprint("<bold><yellow>Hello <green>World","blue")`

Simple _Hello World_, no colors or anything:

`cprint("Hello World")`

### Information

* cprint return the terminal to the default state before continuing the application, so, you can print anything else with python normal print or use applications output normally without interference from cprint.
* cprint does not add a new line to the end of the sentence, you can solve this by using the [cprintln](https://github.com/drhoome/cprint/wiki/cprintln-function) function.
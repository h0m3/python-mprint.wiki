Here are all the functions of mprint, with description, arguments and result.

All the output functions are inside the `mprint` module, so you need to import the mprint module.

**Functions**

- [mprint](https://github.com/h0m3/python-mprint/wiki/Functions#mprint)
- [mprintln](https://github.com/h0m3/python-mprint/wiki/Functions#mprintln)
- [mclear](https://github.com/h0m3/python-mprint/wiki/Functions#mclear)
- [mreset](https://github.com/h0m3/python-mprint/wiki/Functions#mreset)
- [markup](https://github.com/h0m3/python-mprint/wiki/Functions#markup)

# mprint

The `mprint` function prints on screen the text based on tags, you can use as normal print function and print plain text or use our [Markup Language](https://github.com/h0m3/python-mprint/wiki/Our-Markup-Language).

You can also add a default color for your string and a default output, wich can be sys.stderr or a file for example.

Argument | Description | Type
----------|-------------|-----
string | String with text and markup to print | str

Optional Argument | Description | Type | Default
------------------|-------------|------|--------
output | Default output for your text | FILE | sys.stdout
color | Default color for your text | str | ["default"](https://github.com/h0m3/python-mprint/wiki/Our-Markup-Language)

**Return:** `(None)`

**Example**

```python
import sys
mprint.mprint("<color blue><bold>Hello</bold> World!\n</color>", output=sys.stderr ,color="red")
```

# mprintln

The `mprintlm` function only print on screen but add a new line at the end of the data stream, its a simple shortcut to mprint(string+"\n"), but lighter.

Optional Argument | Description | Type | Default
------------------|-------------|------|--------
string | String with text and markup to print | str
output | Default output for your text | FILE | sys.stdout
color | Default color for your text | str | ["default"](https://github.com/h0m3/python-mprint/wiki/Markup-Language#colors)

**Return:** `(None)`

**Example**

```python
mprint.mprintln("<color blue><bold>Hello</bold> World!\n</color>")
```

## mclear

This function is responsable for clearing the screen/window, its faster than `system("clear")` or `system("cls")` since uses Escape Sequency and its portable.

You can also specify a color to clear the screen.

Optional Argument | Description | Type | Default
------------------|-------------|------|--------
color | Color to clear the screen | str | ["default"](https://github.com/h0m3/python-mprint/wiki/Markup-Language#colors)

**Return:** `(None)`

**Example**

```python
mprint.mclear()
```

## mreset

This function resets the terminal for the default color and formatting schema, it not clear the screen, so, you can use at any point of your code. This is faster than `mprint.mprint("<normal><color default><bgcolor default>")` since use alot less processing.

**Return:** `(None)`

**Example**

```python
mprint.mreset()
```

## markup

This functions is used by mprint and mprintln to print result on screen, and this function process all the tags. You can pass a [markup](https://github.com/h0m3/python-mprint/wiki/Our-Markup-Language) string and it will return the Escape Sequency based string without printing on screen.

Argument | Description | Type
----------|-------------|-----
string | String with text and markup to process | str

**Return:** `(str)` String processed using Escape Sequency

**Example**

```python
mprint.markup("<color blue><bold>Hello</bold> World!\n</color>")
```
Here are all the functions of mprint, with description, arguments and result.

All the functions are inside the `mprint` module, so you need to import the mprint module.

**Functions**

- [mprint](https://github.com/h0m3/python-mprint/wiki/Functions#mprint)
- [mprintln](https://github.com/h0m3/python-mprint/wiki/Functions#mprintln)
- [mclear](https://github.com/h0m3/python-mprint/wiki/Functions#mclear)
- [mreset](https://github.com/h0m3/python-mprint/wiki/Functions#mreset)
- [markup](https://github.com/h0m3/python-mprint/wiki/Functions#markup)

# mprint

The `mprint` function prints on screen the text based on tags, you can use as normal print function and print plain text or use our [Markup Language](https://github.com/h0m3/python-mprint/wiki/Our-Markup-Language).

You can also add a default color for your string and a pre-text symbol as arguments

Argument | Description | Type
----------|-------------|-----
string | String with text and markup to print | str

Optional Argument | Description | Type | Default
------------------|-------------|------|--------
color | Default color for your text | str | ["default"](https://github.com/h0m3/python-mprint/wiki/Our-Markup-Language)
symbol | Pre-text symbol to be shown | str | ""

Returns: `(None)`

**Example**

```python
mprint.mprint("<color blue><bold>Hello</bold> World!\n</color>",color="red",symbol="::")
```

# mprintln

The `mprint` function only print on screen but not add a new line at the end of the data stream, the `mprintln` function does that, its a simple shortcut to mprint(string+"\n").

Argument | Description | Type
----------|-------------|-----
string | String with text and markup to print | str

Optional Argument | Description | Type | Default
------------------|-------------|------|--------
color | Default color for your text | str | ["default"](https://github.com/h0m3/python-mprint/wiki/Markup-Language#colors)
symbol | Pre-text symbol to be shown | str | ""

Returns: `(None)`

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

Returns: `(None)`

**Example**

```python
mprint.mclear()
```

## mreset

This function resets the terminal for the default color and formatting schema, it not clear the screen, so, you can use at any point of your code. This is faster than `mprint.mprint("<normal><color default><bgcolor default>")` since use alot less processing.

Returns: `(None)`

**Example**

```python
mprint.mreset()
```

## markup

This functions is used by mprint and mprintln to print result on screen, and this function process all the tags. You can pass a [markup](https://github.com/h0m3/python-mprint/wiki/Our-Markup-Language) string and it will return the Escape Sequency based string that you can handle if you like, without printing on screen.

Arguments | Description | Type
----------|-------------|-----
string | String with text and markup to process | str

Returns: `(str) String processed using Escape Sequency`

**Example**

```python
mprint.markup("<color blue><bold>Hello</bold> World!\n</color>")
```
> This is an advanced topic and should only be changed if you have experience with both python and mprint.

There's two tables that are reference for our engine.

The first is the `formatTable` and the second is the `colorTable`.

# The formatTable

The `formatTable` has all the escape codes organized by tags that the engine uses, by default it looks like:

id | value
---|------
normal | 0
bold | 1
italic | 3
underscore | 4
blink | 5
negative | 6
b | 1
i | 3
u | 4

You can easly add your own tags, since this table is a Python dictionary named `formatTable` inside the mprint module. An example of change is

```python
mprint.formatTable["hidden"] = 7
```

After using this example, you can use the hidden tag. And will fire the escape sequency 7.

# The colorTable

The `colorTable` has all the colors from color and bgcolor uses, by default its look like:

id | value
---|------
black | 0
red | 1
green | 2
yellow | 3
blue | 4
magenta | 5
cyan | 6
white | 7
default | 9
error | 1
warning | 3
info | 4

You can easly add your own color, since this table is a Python dictionary named `colorTable` inside the mprint module. An example of change is:

```python
mprint.colorTable["invisible"] = 8
```

Obviously this wont work since there's no invisible color, but, if theres, the tag "color invisible" would work from now on.

> When adding a color to the text, the function automatically adds 30 into the value from the table, since, foreground/text colors go from 30 to 39, and the same to background, but, 40 is added, so, take that in consideration.
Our language consist (by default) of ten tags, are they

tag | description
----|------------
normal | Set text to default, removing all formatting, but not colors
bold | Set text bold. In some terminals you can get "new colors" with bold
italic | Set text italic, may not work in some terminals
underscore | Add a line under the text
blink | Set text blinking, may not work in some terminal
negative | Invert colors of the text
[color] (https://github.com/h0m3/python-mprint/wiki/Markup-Language/color-tag) | This tag set colors to text
[bgcolor] (https://github.com/h0m3/python-mprint/wiki/Markup-Language/bgcolor-tag) | This tag set background color to text
br | Add a new line ('\n')
tab | Add a tabulation to the text

You also have the shortest version for some arguments:

shortest | same as
---------|--------
b | bold
i | italic
u | underscore

> Only the color and the bgcolor tags expect arguments.

# Limitations

You can normally make alot of combinations to tags, like this example:

```python
mprint.mprintln("<bold><italic><underscore><color blue>Hello </bold><color green>Wor</color>ld!</italic><bold></underscore> Test</bold></color>")
```

But, since our engine is relative new, its not close to handle tag good as html engines and cannot fix errors so nicelly, for that, we made a short list of problems that you can expect:

- You cannot close colors that isn't open, doing that will generate unpredictable results.
- Unknown tags will be completly ignored.
- You can leave open tags normally, this is a feature, not a bug.
- You can add ramdom arguments to tags, they will only be ignored. But if the tags is expecting arguments, it will generate an Exception.
- Since our engine is relative new and simple, another problems may occur. If that happens to you, please, fill a issue report.
- You cannot use upper case letters, different from HTML, our language is case sensitive and all tags are lower case.
- You cannot use '<' and '>' symbols outside a tag. This is a [bug](https://github.com/h0m3/python-mprint/issues/6) that we are trying to fix.

# color tag

The color tag is a tag that set the foreground/text color of your string, just use it with a color as argument.

> You can generate new color if you combine this tag with the bold tag.

**Example**

```python
mprint.mprint("<color green>My name is</color> John!")
```
# bgcolor tag

The bgcolor is reponsable for the background color of your string, just use it with a color as argument.

**Example**

```python
mprint.mprint("<bgcolor green>My name is John!</bgcolor>")
```

# Colors

This are all the colors accepted by both color and bgcolor tag

color|
-----|
black|
red|
yellow|
blue|
magenta|
cyan|
white|
default|

There's also some "complementary colors", that are only shortcuts to real colors, you can use those shortcuts as normal colors:

shortcut | color
---------|------
error | red
warning | yellow
info | blue

> The `default` color sets back the terminal to the default color and undo any color change.
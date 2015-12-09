Our language consist (by default) of eight tags, are they

tag | description
----|------------
normal | Set text to default, removing all formatting, but not colors
bold | Set text bold, also highlighted in some terminals, you can get "new colors" with bold
italic | Set text italic, may not work in some terminals
underscore | Add a line under the text
blink | Set text blinking, may not work in some terminal
negative | Invert colors of the text
color | This tag is special to set colors to text
bgcolor | This tag is special to set background color to text

> Only the color and the bgcolor tags expect arguments (the color)

## Limitations

You can normally make alot of combinations to tags, like this example:

```python
mprint.mprintln("<bold><italic><underscore><color blue>Hello </bold><color green>Wor</color>ld!</italic><bold></underscore> Test</bold></color>")
```

That we used to test our markup engine.

But, since our engine is relative new, its not close to big html languages and cannot handle errors so nicely, for that, we made a short list of problems that you can expect:

- You cannot close tags that isn't open, doing that will generate an exception, and if you handle that exception, you will only get unexpected results.
- You cannot use [unknown, not predeterminated tags](https://github.com/h0m3/python-mprint/wiki/Formatting-Color-Tables), doing that will generate an exception, and if you handle that exception, you will only get unexpected results.
- You can leave open tags normally, this is a feature, not a bug.
- You can add ramdom arguments to tags, they will only be ignored. But if the tags is expecting arguments, it will generate an Exception.
- Since our engine is relative new and simple, another problems may occur. If that happens to you, please, fill a issue report.
- You cannot use upper case letters, different from HTML, our language is case sensitive and all tags are lower case.

## color tag

The color tag is a tag that set the foreground/text color of your string, just use it with a color as argument.

> You can generate new color if you combine this tag with the bold tag.

**Example**

```python
mprint.mprint("<color green>My name is</color> John!")
```
## bgcolor tag

The bgcolor is reponsable for the background color of your string, just use it with a color as argument.

**Example**

```python
mprint.mprint("<bgcolor green>My name is John!</bgcolor>")
```

## Colors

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

> The `default` color sets back the terminal to the default color and undo any color change.
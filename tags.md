cprint work with **tags**, they are similar to HTML tags, but, there's no close tag, every time that you wan't to end printing a text with some style, you can both override this style by another one or clear the style with the `<default>` tag.

### Color tags

* `<black>` = Text black/darkGrey
* `<red>` = Text red/purple
* `<green>` = Text green
* `<yellow>` = Text yellow/brown
* `<blue>` = Text blue
* `<pink>` = Text pink/magenta
* `<cyan>` = Text cyan
* `<white>` = Text white/grey

### Text decoration tags

* `<normal>` = Return text to the normal state¹
* `<bold>` = Bold the text (also change colors brightness)
* `<underline>` = Add a underline in the text
* `<blink>` = Make text blink²
* `<reverse>` = Put _background color_ in text and _text color_ in background.

> * ¹ The _normal_ tag clear only text decoration, not colors.
> * ² May not work with all terminal emulators.

### Tags override

If you try to add two tags like a color, or a text decoration, or maybe two colors together, it will work, but, every tag has some different behavior related to override.

If you try to override a _color tag_, everything thats next to the new color tag will show with that color, theres no color blending, the old color will just be override by the new.

If you try to override a _text decoration tag_³ the two options will blend, so, if you use bold and underline, you will get a bold text with underline.

If you try to mix a _text decoration tag_ with a _color tag_ the two options will blend, and you will get a formated and coloured text, for example, a underline blue text.

> * ³ There's the exception of the normal tag, since the _normal_ tag clear all other text decorations.

### The _default_ tag

The `<default>` tag return the text to the operating system default state, in both color and text decoration, you can use-it everytime that you need to clean a color/decoration to start another.

Theres no need to add the _default_ tag to the end of cprint, since cprint does that automatically at the end of a sentence.
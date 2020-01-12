[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > [Graphics](https://github.com/dmorigin/se_mod_vis/wiki/Graphics) > Graphic Text

The graphic Text is for the representation of any text. A text can consist of one or more parts. It is also possible to specify variables. Which variables are available depends on the selected [data collector](https://github.com/dmorigin/se_mod_vis/wiki/Data-collectors).

**This graphic allows all data collectors.**

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_graphic_text.jpg)

### Variables

Texts allow the setting of variables in the text. Variables are set directly by the data collectors. Which ones are offered depends on the data collector used. The syntax for variables is simple `` %variablename% ``. The string "variablename" must be replaced by the name of the respective variable. The system then inserts the value of the variable at the relevant text position.

## Configuration

The graphic Text contains the following additional configuration options in addition to the standard configurations.

### Font
```
Syntax: font:name:size:color

name : string
size : float
color: color
```
Normally the font configuration is used by the template. However, it can be set individually for this text. This is done with this specification. With the first value "name" the font is selected. The second value "size" specifies the size of the font. This value is special. If the value is 0 (NULL), the size of the font is determined automatically using the "size" configuration.

### Alignment
```
Syntax : alignment:value
Default: left

value: left|l|center|c|right|r
```
Specifies the alignment of the font. This is important when positioning the font. If the alignment is centered, the font is displayed in the middle of the specified position. If the alignment is left, the position is the beginning of the text. If it is right-aligned, the position is the end of the text. If this configuration is not set, the value of the template is used.

### Add text line
```
Syntax: text:value

value: string
```
A single line of text can be defined here. If you want to have a multiline text, you can simply specify this configuration multiple times.

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > [Graphics](https://github.com/dmorigin/se_mod_vis/wiki/Graphics) > Graphic Text
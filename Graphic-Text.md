[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > [Graphics](https://github.com/dmorigin/se_mod_vis/wiki/Graphics) > Graphic Text

The graphic Text is for the representation of any text. A text can consist of one or more parts. It is also possible to specify variables. Which variables are available depends on the selected [data collector](https://github.com/dmorigin/se_mod_vis/wiki/Data-collectors).

**This graphic allows all data collectors.**

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_graphic_text.jpg)

### Variables

Texts allow the setting of variables in the text. The syntax for variables is simply ```%variablename%```. The string "variablename" must be replaced by the name of the respective variable. The system then inserts the value of the variable at the relevant text position. Which variables exist depends on the data collector used. These can be found in the description of the respective [data collector](https://github.com/dmorigin/se_mod_vis/wiki/Data-collectors). You can also use the variables to query interface values. These are as follows:
* **indicator**: Indicates in percent what the status is.
* **min**: Specifies the smallest possible value.
* **max**: Indicates the largest possible value.
* **value**: Specifies the current value.
* **time_hhmmss** Displays the current time in the form of "14:56:02".
* **time_hhmm**: Displays the current time in the form of "14:56".
* **date_ddmmyyyy**: Displays the date in the form of "23.04.2020".
* **date_mmddyyyy**: Displays the date in the form of "04/23/2020".

### Text in SE Text Blocks

An SE text block is a block in SE that consists of only one screen. This can be e.g. the "LCD Panel" or the "Wide LCD Panel". These allow to set a text. Either by pressing the "F" (default key assignment) or by setting it to "Text and Images" by pressing the "Edit Text" button. This text can be retrieved with the separate variable ```%display_text_field%```. The contained text can also have further variables. Except the one mentioned here. Mixing these variables with other variables or text is not allowed.
```
# Allowed
graphic:text
text:%display_text_field%
text:Some other text

# Disallowed
graphic:text
text:My text %display_text_field%
```
Unfortunately the handling in SE is a bit strange. If the block is set to "Script" and you then open the edit box by pressing the "F" key, the text is set but not accessible. If the block is set to "Text and Images" first and then the text is set, it will be applied. Why this is the case, I cannot say. You can also change the LCD panel when the script is active. But you must not forget to set the LCD panel back to "Script".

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
[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > [Graphics](https://github.com/dmorigin/se_mod_vis/wiki/Graphics) > Graphic List

A list is a composition of text, bars and symbols. It does not just display a single indicator, but lists various values. For example, if you have a freight container, you can either display the percentage of full containers, or you can list everything that is in the container. The latter is exactly what a list does.

**This graphic allows all data collectors.**

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_graphic_list.jpg)

## Configuration

In addition to the standard configurations, the graphic list contains the following additional configuration options.

### Definition of the line
```
Syntax: setline:space:lines

space: float
lines: int
```
The value "space" defines the distance between a line and the next line. The second parameter "lines" defines how many lines should be displayed. If this value is 0 (NULL) the number of lines is calculated automatically.

### Automatic scrolling
```
Syntax : autoscroll:value:step
Default: true

value: bool
step : int
```
A list can sometimes become very long. It can happen that the lines become too narrow and therefore unreadable. But since every entry should be displayed, it is necessary to move the list on the Y-axis. This can be switched on or off here. The shift is always line based. The list is moved alternately up and down. The shift is carried out with each update. That means how smooth this action is depends on how the interval is set. A good value for the interval in such a case is 2sec. It is recommended to make sure that the interval for the data collectors is not set to 2sec.

The first parameter indicates whether the function should be used or not. The second parameter specifies by how many lines the list should be moved.

### Set the text display
```
Syntax : text:visible:style
Default: true:normal

visible: bool
style : normal|onlyname|onlyminvalue
```
Determines how and whether the text of a line should be displayed. If the parameter "visible" is set to "true", a text is displayed. Otherwise not. If the text is displayed, you can define what should be displayed. The following values are possible for the parameter "style":
* **normal**: Is also the default value. Shows the name of the entry, together with the current value and the maximum value.
* **onlyname**: Only the name of the entry is displayed.
* **minvalue**: In addition to the name of the entry, the current value of the entry is displayed. But not its maximum value.

### Display symbols
```
Syntax : icon:value
Default: false

value: bool
```
Determines whether an icon should be displayed for the entry. The symbol is only displayed if one is found for the respective entry. The symbol is always displayed at the beginning of a line.

### Setting the bar display
```
Syntax : bar:embedded:style:thickness:type:bgcolor

embedded : bool
style    : simple|segments|tiles
thickness: float
type     : r|relative|a|absolute
bgcolor  : color
```
If a bargraph is to be displayed, it is necessary to set this configuration. Then the display is activated automatically. The individual parameters determine how the bar should be displayed. If the parameter "embedded" is set to "true", the bar is displayed behind the text instead of under the text. In this case the parameters "thickness" and "type" have no meaning. The parameter "style" defines how the bar should look like. The same styles are possible as described [here](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-Bar#set-style). The parameter "thickness" defines the thickness of the bar. The parameter is not evaluated if "embedded" is set to "true". The parameter "type" indicates whether the specification of "thickness" is an absolute or relative specification. If it is relative, the thickness is determined by the text height. The last parameter "bgcolor" specifies the background color for the bar.

### Show all
```
Syntax : visibility:operator:threshold

visible   : bool
operator  : (equal|==)|(unequal|!=)|(less|<)|(greater|>)|(lessequal)|(<=)|(greaterequal)|(>=)
threashold: float
```
With this configuration you can define the condition from when an entry should be displayed and when not. The default setting is that all entries with an indicator greater than 0 (NULL) are displayed. The configuration is as follows:
```visibility:greater:0.0```
* **operator**: Determines how the indicator should be compared with the threshold value.
* **threshold**: Determines the threshold value.

At this point, something must be retrieved. The operator returns "True" or "False" as result. Whenever the operator returns "True", the entry is displayed. If the operator returns "False", the entry is not displayed. The indicator (value between -1.0 and +1.0) is always checked against the threshold value. This means that the indicator is always on the left side of the operator and the threshold value on the right side. A few examples:
```
# Show entry if indicator is greater 0.2
visibility:greater:0.2

# Show entry if indicator is equal 0.0
visibility:equal:0.0

# Show entry if indicator is less 0.9
visibility:less:0.9
```
For example, if you would like to get a list that shows you which ores you still have to get, it could look something like this:
```
graphic:list:items
check:inventory:::ore
visibility:less:0.2
```

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > [Graphics](https://github.com/dmorigin/se_mod_vis/wiki/Graphics) > Graphic List
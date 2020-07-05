[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > Configuration and syntax

## Basics

To understand all the following configurations a few words in advance. Before we can really get started. The structure of the configuration follows 2 principles.
1. It is line based. This means that there is always exactly one setting per line.
2. It is key & parameter based. This means that a single setting always consists of a keyword and the associated options. The key and parameters are separated by the colon ":". How many parameters a setting allows depends on the setting itself.

A small example:
```
key1:parameter1
key2:parameter1:parameter2
```

## Hierarchy

A configuration can be structured in a hierarchy. This means that some settings allow further settings that are only valid if they are under this setting. Here is a small example. If you want to configure a screen you have to do this with the keyword ```screen```. Any configuration of graphics is only allowed below the setting of a ```screen```.

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_syntax_structure.jpg)

```
screen:0

graphic:text
text:Hello
```

In the example, the first screen of a block is configured. Each screen can contain several graphics. The block itself cannot contain any graphics. The following is therefore not allowed:

```
graphic:text
text:Mein Text

screen:0
```
This would lead to an error message. The following example shows a situation that you have in a cockpit, for example:

```
screen:0

graphic:text
text:First Display


screen:1

graphic:text
text:Second Display
```

## Where is what configured?

The configuration is written into the ```Custom Data``` field of the respective block. The [System configuration](https://github.com/dmorigin/se_mod_vis/wiki/System-configuration) is stored in the ```Custom Data``` field of the PB that containes this script. The configuration of the respective screens is written in the ```Custom Data``` field of the respective block containing the screens.

This decision was made because a configuration in a single ```Custom Data``` field becomes quickly too large and too confusing. The more screens you configure the more confusing it becomes. Which makes modifications and corrections increasingly difficult. But it also has a consequence. Because in blocks with several screens the VIS can collide with another script.

## Comments

The configuration allows to use comments. The above principle applies here as well. A single line can only contain one comment or setting at a time. But never both at the same time. A comment starts either with the hash symbol "#" or two slashes "//". It must be placed at the beginning of a line. The whole line is ignored from then on.

```
# First display
screen:0

// check oxygen fill rate
graphic:bar
check:oxygen
```

## Variables

With version v0.50 it is possible to define variables within a configuration. Variables can be defined everywhere and you can assign any value to them. A variable consists of a key-value pair. Leading with a ```$``` Dollar sign. The variable can then be used anywhere in the configuration. The value assigned to the variable is then used as the value parameter.

The following example shows how to create a variable with different values.
```
$bcount:Block Count %blockcount%
$white:255,255,255

screen:0
```
If a key starts with a dollar sign, this key is interpreted as a variable name. The dollar character is followed by the name of the variable without any other characters. The value of the variable is separated from the key by a colon.

The next example shows how a variable can be used.
```
graphic:text:on
font:::$(white)
check:thruster:::break
text:$(bcount)
```
To use a variable, the name of the variable is put in round brackets. The whole thing is again introduced with a dollar sign. As with the definition.

## Data Types

|Data Type|Short|Example|Description|
|------------|------------|------------|------------|
|Boolean|bool|true, false|This data type knows only two states. True or False. In the configuration it is therefore represented with the two keywords "true" and "false". In the documentation the data type is specified with "bool".|
|Integers|int|-10, 9|Integers are displayed exactly as they are known. They may only contain the characters 0 to 9 and the hyphen at the beginning if the value is to be negative. In the documentation, the data type is specified as "int".|
|Floating point|float|3.932|Floating point numbers are an approximate representation of a real number. The set of floating point numbers is a subset of the rational numbers. It may only contain the characters 0 to 9 and the period '.' to separate the decimal places and the hyphen at the beginning for a negative value. In the documentation, the data type is specified as "float".|
|Strings|string|Hello|Strings are a collection of arbitrary characters. Almost. Currently not allowed are the colon ':' and '\n' ( New Line ). Since they are part of the syntax. It is planned to allow strings to be enclosed in double quotes to remove the restriction with the colon. In the documentation the data type is specified with "string".|
|Vector|vec2,vec3,vec4|1.0,2.0,3.0|Vectors consist of at least 2 scalars (floating point number). They are mainly used to give coordinates. Vectors with 2 to 4 axes are supported. The scalars are separated with a comma ';'. The axes are named as follows: x,y,z,w. In the documentation, the data type is specified with "vec2|vec3|vec4".|
|Color|color|255,255,255|The color model used here is the RGB model with integers. Here, the values for the colors red, green and blue are given with an integer value between 0 and 255. The value 0 is the smallest illumination and 255 the maximum. Optionally, an alpha value can also be specified. The individual colors are separated with a comma, as with vectors. In the documentation the data type is specified with "color".|

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > Configuration and syntax
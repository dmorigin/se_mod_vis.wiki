[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > Data Types

In the [Basics](https://github.com/dmorigin/se_mod_vis/wiki/Configuration-and-Syntax) I have already explained some things about configuration. Here it is therefore about the different data types. Which can be used in the configuration.

### Data type: Boolean

This data type knows only two states. True or False. In the configuration it is therefore represented with the two keywords "true" and "false". In the documentation the data type is specified with "bool".

```
key:true
```

### Data type: Integers

Integers are displayed exactly as they are known. They may only contain the characters 0 to 9 and the hyphen at the beginning if the value is to be negative. In the documentation, the data type is specified as "int".

```
key:203
```

### Data type: Floating point

Floating point numbers are an approximate representation of a real number. The set of floating point numbers is a subset of the rational numbers. It may only contain the characters 0 to 9 and the period '.' to separate the decimal places and the hyphen at the beginning for a negative value. In the documentation, the data type is specified as "float".

```
key:30.054
```

### Data type: Strings

Strings are a collection of arbitrary characters. Almost. Currently not allowed are the colon ':' and '\n' ( New Line ). Since they are part of the syntax. It is planned to allow strings to be enclosed in double quotes to remove the restriction with the colon. In the documentation the data type is specified with "string".

```
key:This is a text
```

### Data type: Vector

Vectors consist of at least 2 scalars (floating point number). They are mainly used to give coordinates. Vectors with 2 to 4 axes are supported. The scalars are separated with a comma ';'. The axes are named as follows: x,y,z,w. In the documentation, the data type is specified with "vec2|vec3|vec4".

```
# 3D Vector
xyz:2,5,1
```

### Data type: Colors

The color model used here is the RGB model with integers. Here, the values for the colors red, green and blue are given with an integer value between 0 and 255. The value 0 is the smallest illumination and 255 the maximum. Optionally, an alpha value can also be specified. The individual colors are separated with a comma, as with vectors. In the documentation the data type is specified with "color".

```
# A RGB color
key:0,88,151

# A RGB color with an alpha value
key2:0,88,151,255
```

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > Data Types
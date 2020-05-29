[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > Configuration and syntax

## Basics

To understand all the following configurations a few words in advance. Before we can really get started. The structure of the configuration follows 2 principles.
1. It is line based. This means that there is always exactly one configuration per line.
2. It is key & options based. This means that a single configuration always consists of a keyword and the associated options. The key and options are separated by the colon ":". How many options a keyword allows depends on the keyword itself.

A small example:
```
key1:option1
key2:option1:option2
```

## Hierarchy

A configuration can be structured in a hierarchy. This means that some configurations allow further configurations that are only valid if they are under this configuration. Here is a small example. If you want to configure a screen you have to do this with the keyword "display". Any configuration of graphics is only allowed below the configuration of a screen.

```
display:0

graphic:text
text:Mein Text
```

In the example, the first screen of a block is configured. Each screen can contain several graphics. The block itself cannot contain any graphics. The following is therefore not allowed:

```
graphic:text
text:Mein Text

display:0
```
This would lead to an error message. The following example shows a situation that you have in a cockpit, for example:

```
display:0

graphic:text
text:First Display


display:1

graphic:text
text:Second Display
```

Here the screens with the respective index 0 and 1 are addressed and provided with a text display. For information on which configuration creates a new block in the hierarchy, refer to the documentation.

## Where is what configured?

The configuration is written into the "Custom Data" field of the respective block. The [System configuration](https://github.com/dmorigin/se_mod_vis/wiki/System-configuration) is stored in the Custom Data field of the PB. The configuration of the respective screens is written in the Custom Data field of the respective block containing the screen.

This decision was made because a configuration in a single field quickly becomes too large and too confusing. The more screens you configure the more confusing it becomes. Which makes modifications and corrections increasingly difficult. But it also has a consequence. Because in blocks with several screens the VIS can collide with another script.

## Comments

The configuration allows to use comments. The above principle applies here as well. A single line can only contain one comment or configuration at a time. But never both at the same time. A comment starts either with the hash symbol "#" or two slashes "//". It must be placed at the beginning of a line. The whole line is ignored from then on.

```
# First display
display:0

# check oxygen fill rate
graphic:bar
check:oxygen
```

## Variables

With version v0.50 it is possible to define variables within a configuration. Variables can be defined everywhere and you can assign any value to them. A variable consists of a key-value pair. Leading with a ```$``` Dollar sign. The variable can then be used anywhere in the configuration. The value assigned to the variable is then used as the configuration parameter.

The following example shows how to create a variable with different values.
```
display:0
$bcount:Block Count %blockcount%
$white:255,255,255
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

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > Configuration and syntax
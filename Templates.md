[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > Templates

Templates form the heart of all representations. The basic idea is that you can create templates to use them later for a screen. This is always useful if you use representations several times. If you use the system of templates, you only need to change the template. This will have an effect on all displays that use this template.

Once you have created one, it is still possible to modify the template. For example, you can overwrite fonts or colors or add more graphics. However, it is not possible to change or remove existing graphics that are part of a template.


***
_**Note:**_
Currently, the system of templates is not fully implemented. Therefore, no own templates can be created at present. There are only some standard templates which can be used.
***

## Create a new template

This is quite simple. A template that can be used later is created as part of the system configuration. Select your PB which runs this script and add the following line to the configuration:

```
template:New Template
```

After that you can configure the template as you like. If you then want to use the template for a screen, use the configuration: usetemplate.

```
display:0
usetemplate:New Template
```

From this point on, the template "New Template" is used for the screen. It is also possible to use several templates at the same time. Please note that each template overwrites the configuration of the previous template and adds more and more graphics. The templates are applied in the order in which they were specified.

```
display:0
usetemplate:Base
usetemplate:Title
```

First the template "Base" is applied and then the template "Title".

## Default templates

With the templates come a few standard templates. Which can be used for your own presentations and templates. These are currently the following:
```
Default_Base:
  font:debug:0.8:179,237,255
  alignment:left
  bgcolor:0,88,151

Default_BaseBlack:
  font:debug:0.8:255,255,255
  alignment:left
  bgcolor:0,0,0

Default_Transparent:
  font:debug:0.8:0,88,151
  bgcolor:0,0,0
```

## Configuration

### Use template
```
Syntax: usetemplate:name

name: string
```
The name of an existing template is expected as value. If the name is empty or the template does not exist, an error is output.

### Refresh interval
```
Syntax : refresh:time
Default: 5.0

time: float
```
Specifies the interval at which a screen should be refreshed. It is specified as a floating point number and specifies the value in seconds. A value of 1.0 therefore means 1sec. It is not recommended to enter values below 1sec.

### Background color
```
Syntax : bgcolor:color
Default: 0,88,151
```
This is the color of the background, which is used for the entire screen. An alpha value can also be specified here. This will be ignored. For transparent LCD's the color black (0, 0, 0) is used for a transparent background. Any other color will produce an opaque background.

### Font
```
Syntax : font:name:size:color
Default: Debug:0.8:179,237,255

name: string
size: float
color: color
```
This specification can be used to define the general font that applies to the entire template. Unless otherwise specified for a graphic, this font is used.

### Font alignment
```
Syntax : alignment:value
Default: left

value: center|c|left|l|right|r
```
Specifies the alignment of the font. This is important when positioning the font. If the alignment is centered, the font is displayed in the middle of the specified position. If the alignment is left, the position is the beginning of the text. If it is right-aligned, the position is the end of the text.

### Start new graphic
```
Syntax: graphic:type:(options)+

type: string
```
With this configuration a new graphic is started. Which graphics are possible can be read in the configuration via [Graphics](https://github.com/dmorigin/se_mod_vis/wiki/Graphics). A new block in the hierarchy is also created here at the same time. Since a graphic can contain various other configurations. The first value "type" is the type of the graphic.

Further values can be assigned to the configuration. However, these are dependent on the graphic used.

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > Templates
[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > System configuration

The system configuration maps basic settings that apply to the script as a whole. This configuration is made in the Custom Data field of the PB.

## Configurations:

### Filter for blocks with screens
```
Syntax : displaytag:name
Default: "[VIS]"

name: string
```

Here you can define the name that the system uses to search for available blocks. Each block is listed which has at least one screen. If the name of such a block contains the value specified here, the system uses it.

### Create template
```
Syntax: template:name

name: string
```

With this configuration a new template can be created which can be used for a screen. As value the name of the [Template](https://github.com/dmorigin/se_mod_vis/wiki/Templates) is expected. This configuration starts a new block in the hierarchy. In this block all configurations are possible which a [Template](https://github.com/dmorigin/se_mod_vis/wiki/Templates) allows.

***
_**Hinweis:**_
The [Templates](https://github.com/dmorigin/se_mod_vis/wiki/Templates) are currently not fully implemented! For more information see the [Template](https://github.com/dmorigin/se_mod_vis/wiki/Templates) documentation.
***

### Configuration: Console
```
Syntax: console:name

name: string
```

This configuration allows you to redirect this output on the console to another screen. The name of the block to be used for the new output is expected as parameter.

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > System configuration
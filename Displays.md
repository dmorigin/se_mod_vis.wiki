[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > Display

A screen is considered a virtual screen. All graphics are displayed on this virtual screen, but not on the actual screen. This allows us to combine several screens into a group. This allows all graphics to be extended over all screens in the group. Therefore we always speak of a virtual screen and a physical screen.

## Displays in SE

Screens are implemented as texture. A screen that you see in the game is a graphic model on which a texture is placed in one place, which contains the content you have defined. A block can also have several screens. For the administration such a block contains a SurfaceProvider. The individual screens can be obtained from the SurfaceProvider. The individual screens are addressed via an index. The first screen has the index 0 (NULL). Every other screen has an index > 0.

## Grouping LCD panels

It is possible to combine several LCD panels into one large screen. For this to work it is necessary to observe one condition. All individual screens must be identical. In general it is possible to mix screens. However, this can lead to unpredictable effects. In general it is important that the grouped lcd panels have the same display area. If two different blocks have identical settings for the screen, they may well function together as one large screen.

The screens can be grouped by assigning them to a group. A group consists only of a name. The first LCD panel that the system sees and contains a group also creates the group. All other LCD panels with the same group name are then added to this group.

The last thing you need to do is to tell the system where each LCD panel is located within the group. This is done by specifying a vector (x,y). The coordinate 0,0 is the upper left corner. The group is then expanded in the direction of the lower right corner.

A few small examples
```
# Display group with 2 panels

# First block
display:0:TwoLCDs:0,0

# Second block
display:0:TwoLCDs:1,0
```
In this screen, two screens are arranged next to each other. The second one is right next to the first one.

```
# Display group with 4 panels

#First block
display:0:FourLCDs:0,0

# Second block
display:0:FourLCDs:0,1

# Thrid block
display:0:FourLCDs:1,0

# Fourth block
display:0:FourLCDs:1,1
```
Here 4 screens are combined to a group. The screens are arranged in two rows with two screens next to each other.

## Configuration

### Create a new display
```
Syntax: display:index:group:position

index   : int
group   : string (optional)
position: vec2 (optional)
```

This configuration is used to prepare a screen for displaying graphics. Any graphics can only be configured below this configuration. This configuration therefore creates a new block in the hierarchy. As "index" you have to enter the number of the screen you want to use. The default value is 0, because every block containing a SurfaceProvider always contains at least one screen. The other two parameters are optional and only necessary if you want to group multiple screens.

If you want to group screens you have to enter the name of the group for "group". The relative position of the screen within the group is specified with "position". _Please use only integers here!_

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > Display
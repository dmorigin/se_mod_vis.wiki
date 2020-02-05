[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > Getting Started

You want to start right now? You've come to the right place. Despite all the possibilities, it's not that complicated. First of all you need a programmable block and a screen. The script searches internally for all blocks that have screens. If such a block is found it checks if the tag "[VIS]" is included in the name of the block. If so, it is configured for the display. Now you can configure the screen and something will be displayed. As an example we will display a "Hello World!"

Let's go!

### step 1: Setting up the programmable block

First subscribe to the script in the Steam Workshop ( [click](https://steamcommunity.com/sharedfiles/filedetails/?id=1984514349&tscn=1580932022]) ). Then place a programmable block. Press "Edit" then "Browse Scripts" and search for "Visual Information System". Select it and press "Copy to Editor". Confirm with "OK" and the script will start. The screen of the programmable block should now show some activity. This screen is used as a console. If there are no red entries, everything should be clear.
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_01.jpg)
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_02.jpg)
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_03.jpg)

## Step 2: Publication of the display

Now you need a screen on which you want to display your information. For me this screen is called "LCD Panel 1". The script looks for blocks with available screens and the tag "[VIS]". So rename your screen to "LCD Panel 1 [VIS]". Switch to your programmable block and press "Recompile" once. This will restart the script.
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_04.jpg)

_**Note**_
The script does not automatically re-read the configurations. Since reading and processing this has a rather large impact on the performance of the game. So if you change something, press "Recompile" once.

Your screen will now appear in the console: "Provider[LCD Panel 1 [VIS]] settings read". The script has now recognized the screen. But the screen does not show anything yet. Because we have not configured anything yet. We will do that in the next step.
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_05.jpg)

### Setp 3: Configure the display

Next, we have to tell the script which screen we want to use in each block. Some blocks have several screens, which can be addressed by an index. The index always starts with 0 (NULL). Therefore the default value here is also "0". Now select your screen in the block list and press "Custom Data". There you enter the following lines:
```
display:0

graphic:text
alignment:center
text:Hello World!
```
Afterwards a click on "Recompile" and you will see a display. Now we have our "Hello World!" on the screen. Congratulations! You have just created your first screen. All screens work on the same principle.
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_06.jpg)

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > Getting Started
[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > Getting Started

You want to start right now? You've come to the right place. Despite all the possibilities, it's not that complicated. First of all you need a programmable block and a display. The script searches internally for all blocks that have displays. If such a block is found it checks if the tag "[VIS]" is in the name of the block. If so, it is configured for the display. Now you can configure the display and something will be shown. As an example we will display a "Hello World!"

Let's go!

### step 1: Setting up the programmable block

First subscribe to the script in the Steam Workshop (click). Then place a programmable block. Press "Edit" then "Browse Scripts" and search for "Visual Information System". Select it and press "Copy to Editor". Confirm with "OK" and the script will start. The display of the programmable block should now show something. This display is used as console. If there are no red entries, everything should be clear.
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_01.jpg)
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_02.jpg)
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_03.jpg)

## Step 2: Publication of the display

Now you need a display on which you want to show your information. For me this display is called "LCD Panel 1". The script looks for blocks with available displays and the tag "[VIS]". Rename your display as "LCD Panel 1 [VIS]". Switch to your programmable block and press "Recompile" once. To restart the script.
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_04.jpg)

_**Note**_
The script does not automatically re-read the configurations. Since reading and processing this has a rather large impact on the performance of the game. So if you change something, press "Recompile" once.

In the console your display will now show: "Provider [LCD Panel 1 [VIS]] settings read". The script has now recognized the display. The display, however, shows nothing yet. Because we have not configured anything yet. We will do that in the next step.
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_05.jpg)

### Setp 3: Configure the display

Next, we have to tell the script which display we want to use in each block. Some blocks have several displays which can be addressed via an index. The index always starts with 0 (NULL). Therefore the default value here is also "0". Now select your display in the block list and press "Custom Data". There you enter the following lines:
```
display:0

graphic:text
alignment:center
text:Hello World!
```
Afterwards a click on "Recompile" and you will see a a text. Now we have our "Hello World!" on the display. Congratulations! You have just created your first visualization. All visualizations work on the same principle.
![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_getting_started_06.jpg)

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > Getting Started
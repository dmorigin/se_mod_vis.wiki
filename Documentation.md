[Home](https://github.com/dmorigin/se_mod_vis/wiki) > Documentation

## What is the VIS?

The VIS is a script that allows you to display collected information graphically on a display in the game. The type of graphical representation can vary regardless of the data source. Whenever you want to see the content of the inventory or the filling level of the oxygen tank, you can use this script.

## Basic understanding

To be able to handle the script correctly, I would like to mention a few things in advance. First, the script is built around the processing of jobs. Every action that is created also creates a job. Only one job can be executed in a frame at a time. It can happen that a job needs several frames until it is completely processed. This should keep the impact on the game as low as possible. This also has the consequence that only one display can be updated at a time. This means that the number of displays used has no influence on the FPS, but the more displays are used, the longer it takes to update all of them.

## Content

* [Getting Started](https://github.com/dmorigin/se_mod_vis/wiki/Getting-Started)
* [Configuration and syntax](https://github.com/dmorigin/se_mod_vis/wiki/Configuration-and-syntax)
* [Data types](https://github.com/dmorigin/se_mod_vis/wiki/Data-types)
* [System configuration](https://github.com/dmorigin/se_mod_vis/wiki/System-configuration)
* [Templates](https://github.com/dmorigin/se_mod_vis/wiki/Templates)
* [Displays](https://github.com/dmorigin/se_mod_vis/wiki/Displays)
* [Graphics](https://github.com/dmorigin/se_mod_vis/wiki/Graphics)
* [Data collectors](https://github.com/dmorigin/se_mod_vis/wiki/Data-collectors)
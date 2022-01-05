## Table of Contents
* [Quick Start](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#quick-start)
* [Modding: Prerequisites](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#modding-prerequisites)
* [Modding: Adding Animations (Part 1)](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#modding-adding-animations-part-1)
* [Modding: Adding Animations (Part 2 - DirectX format)](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#modding-adding-animations-directx-format)
* [Modding: Adding Animations (Part 2 - FBX format)](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#modding-adding-animations-fbx-format)

## Quick Start
ZomboLewd is an **animation framework** that is made to aid mods on animations, sounds, assets, models, and other things related to sexual-related acts in Project Zomboid. Its functionalities are intentionally limited to incentivize community involvement as we join together to create a lewder experience in Project Zomboid.

While in-game, you can masturbate by **Right-clicking** to show the context menu.

![](https://i.imgur.com/Lu03EpU.png)

If you have NPC mods installed or in the future whenever PZ updates with official NPC support, you can **right-click** them to activate a scene immediately.

![](https://i.imgur.com/sIVrCq6.png)

## Modding: Prerequisites
If you want to start modding for ZomboLewd, you will need a few basic programs to start.

* A text editor capable of editing code. My personal go-to is [Visual Studio Code](https://code.visualstudio.com/) or if you want something more lightweight to get the job done, [Notepad++](https://notepad-plus-plus.org/downloads/).

## Modding: Adding Animations (Part 1)
The easiest way to start adding your own custom animations is to download the [modding template for ZomboLewd](https://github.com/G-Vodan/LLZomboLewd/tree/development/_Mod_Template_For_ZomboLewd) and install it like any regular mod in your Project Zomboid's mod folder.

## Modding: Adding Animations (DirectX format)
The best way to edit .X files (at the time of writing) is to download the program [FragMotion](http://www.fragmosoft.com/fragMOTION/). It is quite a dated program and does not have all the features like your more contemporary animation program but it is the fastest way to edit and replace animations already in Project Zomboid.

Here are the official instructions from Jaivosdents:
1. Download FragMotion and activate a 7-day trial every week.
2. Take an animation from ZomboLewd's anims_X folder or within Project Zomboid/media/Anims_X
3. Open the animation in FragMotion
4. Click on the animation name on the hierarchy top right
5. Modify the name from properties
6. Click on **Select Bones**, on the tools windows on the bottom right
7. Go to **Windows > Keyframe Editor** and then remove everything except for the first and last frame
8. Close the **Keyframe Editor**, then click on **Windows > Keyframe Slide**.
9. Then on the bottom, move the frame scale begin animating the model

## Modding: Adding Animations (FBX format)
**Coming Soon**. Our modders are still currently looking for ways to make FBX work well which will supersede the DirectX method in the future. Stay tuned!
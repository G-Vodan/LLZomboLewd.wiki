## Table of Contents
* [Quick Start](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#quick-start)
* [Modding: Prerequisites](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#modding-prerequisites)
* [Modding: Adding Animations (Part 1)](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#modding-adding-animations-part-1)
* [Modding: Adding Animations (Part 2 - DirectX format)](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#modding-adding-animations-directx-format)
* [Modding: Adding Animations (Part 2 - FBX format)](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#modding-adding-animations-fbx-format)
* [Modding: Adding Animations (Part 3 - XML Editing)](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#modding-adding-animations-part-3---xml-editing)
* [Modding: Adding Animations (Part 4 - Animation Config)]()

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

## Modding: Adding Animations (Part 3 - XML Editing)
Once you have finished exporting a **.X** or **.fbx** file, navigate to your _Mods_Template_For_ZomboLewd you downloaded from Part 1, then click into **media/anims_X/Bob**.

Save your new animation into this folder.

![](https://i.imgur.com/cpUUJoG.png)

Next, navigate to **media/AnimSets/player/actions** in within the same mod. Clone the file named **__AnimSetTemplate.xml**, and name the file appropriately to what the animation should be. Open up the .XML file, it should look something like this:

```xml
<?xml version="1.0" encoding="utf-8"?>
<animNode>
	<m_Name>YOUR_ANIMATION     (SHOULD BE SAME AS lua/shared/ZomboLewd/AnimationConfigs/YOUR_ANIMATION.lua)</m_Name>
	<m_AnimName>	ANIMATION_FILE_NAME_ENDING_IN_X_OR_FBX (LOCATED IN anims_X/actorName/YOUR_ANIMATION.x)	</m_AnimName>
	<m_deferredBoneAxis>Y</m_deferredBoneAxis>
	<m_SyncTrackingEnabled>false</m_SyncTrackingEnabled>
	<m_SpeedScale>1.05</m_SpeedScale>
	<m_BlendTime>0.10</m_BlendTime>
	<m_Conditions>
		<m_Name>PerformingAction</m_Name>
		<m_Type>STRING</m_Type>
		<m_StringValue>YOUR_ANIMATION      (SHOULD BE SAME AS lua/shared/ZomboLewd/AnimationConfigs/YOUR_ANIMATION.lua)</m_StringValue>
	</m_Conditions>
	<m_SubStateBoneWeights>
		<boneName>Dummy01</boneName>
		<weight>1.0</weight>
	</m_SubStateBoneWeights>
</animNode>
```

> Line 3: <m_Name>YOUR_ANIMATION(SHOULD BE SAME AS lua/shared/ZomboLewd/AnimationConfigs/YOUR_ANIMATION.lua)</m_Name>

Make up a name that will be used as the identifier in-game for this animation. The game and ZomboLewd will reference this name in order to fetch the animation.

Example:
```xml
<m_Name>MyAnimation</m_Name>
```

> Line 4: <m_AnimName>	ANIMATION_FILE_NAME_ENDING_IN_X_OR_FBX (LOCATED IN anims_X/actorName/YOUR_ANIMATION.x)	</m_AnimName>

This should be the same name as the animation you saved at the beginning of Part 3, located in **media/anims_X/Bob**. Do not include file extensions.

Example:
> Saved an animation to media/anims_X/Bob/Bob_Animation_File.fbx
```xml
<m_AnimName>Bob_Animation_File</m_AnimName>
```

> Line 12: <m_StringValue>YOUR_ANIMATION      (SHOULD BE SAME AS lua/shared/ZomboLewd/AnimationConfigs/YOUR_ANIMATION.lua)</m_StringValue>

Use the same name as Line 3 here.

Example:
```xml
<m_StringValue>MyAnimation</m_StringValue>
```

Save the file.

## Modding: Adding Animations (Part 4 - Animation Configuration)

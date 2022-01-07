## Table of Contents
* [Quick Start](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#quick-start)
* [Modding: Prerequisites](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#modding-prerequisites)
* [Modding: Adding Animations (Part 1)](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#modding-adding-animations-part-1)
* [Modding: Adding Animations (Part 2 - DirectX format)](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#modding-adding-animations-directx-format)
* [Modding: Adding Animations (Part 2 - FBX format)](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#modding-adding-animations-fbx-format)
* [Modding: Adding Animations (Part 3 - XML Editing)](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#modding-adding-animations-part-3---xml-editing)
* [Modding: Adding Animations (Part 4 - Animation Config)](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#modding-adding-animations-part-4---animation-configuration)
* [Modding: Adding Animations (Part 5 - Testing)](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#modding-adding-animations-part-5---testing)
* [Modding: Adding Animations (Part 6 - Troubleshoot)](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#modding-adding-animations-part-6---troubleshooting)
* [Modding: Animation Events](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#modding-animation-events-part-1)
* [Modding: Programming APIs (Part 1 - Playing Animations)](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#modding-zombolewds-programming-apis)
* [Modding: Programming APIs (Part 2 - Animation Callbacks)](https://github.com/G-Vodan/LLZomboLewd/wiki/Project-Zombolewd-Framework#modding-zombolewds-programming-apis---callbacks)

## Quick Start
ZomboLewd is an **animation framework** that is made to aid mods on animations, sounds, assets, models, and other things related to sexual-related acts in Project Zomboid. Its gameplay functionalities are intentionally limited to incentivize community involvement as we join together to create a lewder experience in Project Zomboid.

While in-game, you can masturbate by **Right-clicking** to show the context menu.

![](https://i.imgur.com/Lu03EpU.png)

If you have NPC mods installed or in the future whenever PZ updates with official NPC support, you can **right-click** them to activate a scene immediately.

![](https://i.imgur.com/sIVrCq6.png)

## Modding: Prerequisites
If you want to start modding for ZomboLewd, you will need a few basic programs to start.

* A text editor capable of editing code. My personal go-to is [Visual Studio Code](https://code.visualstudio.com/) or if you want something more lightweight to get the job done, [Notepad++](https://notepad-plus-plus.org/downloads/).
* An animation program (if you want to animate). A popular free choice is [Blender](https://www.blender.org/) (however Blender doesn't work for editing .X files, see below). 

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

If you already have a template .FBX file that already works as a replacer for animations for Project Zomboid, this should also work just as well in the meantime.

## Modding: Adding Animations (Part 3 - XML Editing)
Once you have finished exporting a **.X** or **.fbx** file, navigate to your _Mods_Template_For_ZomboLewd you downloaded from Part 1, then click into **media/anims_X/Bob**.

Save your new animation into this folder. Feel free to remove the animations already in the directory, they were there to give you an example of how they should be placed.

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

Make up a name that will be used as the identifier in-game for this animation. The game and ZomboLewd will reference this name in order to fetch the animation. Make sure to make it unique; if another animation mod uses the same name, it **may potentially overwrite your animation**.

**Example:**
```xml
<m_Name>MyAnimation</m_Name>
```

> Line 4: <m_AnimName>	ANIMATION_FILE_NAME_ENDING_IN_X_OR_FBX (LOCATED IN anims_X/actorName/YOUR_ANIMATION.x)	</m_AnimName>

This should be the same name as the animation you saved at the beginning of Part 3, located in **media/anims_X/Bob**. Do not include file extensions.

**Example:**
> Saved an animation to media/anims_X/Bob/Bob_Animation_File.fbx
```xml
<m_AnimName>Bob_Animation_File</m_AnimName>
```

> Line 12: <m_StringValue>YOUR_ANIMATION      (SHOULD BE SAME AS lua/shared/ZomboLewd/AnimationConfigs/YOUR_ANIMATION.lua)</m_StringValue>

Use the same name as Line 3 here.

**Example:**
```xml
<m_StringValue>MyAnimation</m_StringValue>
```

Save the file.

## Modding: Adding Animations (Part 4 - Animation Configuration)
Navigate to **media/lua/shared/ZomboLewd/AnimationConfigs** in within the same mod. Clone the file named **__AnimationConfigTemplate.lua** and name it the same as Line 3 from your XML file in Part 3.

**Example:**
> MyAnimation.lua

Open up the Lua file and read the instructions contained within. We have included **Blowjob.lua** and **StrokeCock.lua** as references you can use to help edit your custom Lua animation config. Feel free to remove them afterwards. It should look like this:

```lua
require "ZomboLewd/ZomboLewdAnimationList" --- Always include this at the top

--[[
	SEX_ACT_NAME is a unique identifier for the framework to use when choosing this animation. It serves no
	purpose other than to index it. Make sure this value is unique. if another animation sex mod uses the same SEX_ACT_NAME,
	it may potentially overwrite your own animation. A good way to make it unique is to include your creator name and the sex act name.
	It will also help organize and separate your own animations from the others.

	Example:
			ZomboLewdAnimationList["QueuedResonance_Doggy_Style"] = {
]]

ZomboLewdAnimationData["SEX_ACT_NAME"] = {
	--[[
		Determines the type of sex act this animation is. Here are some values you can set on this parameter:
				ZomboLewdActType.Masturbation
				ZomboLewdActType.Intercourse
	
		Refer to shared/ZomboLewd/ZomboLewdAnimationList for more Act types you can set. If the ActType is Intercourse, make sure
		you have another 
	]]
	ActType = ZomboLewdActType.Intercourse,

	--[[
		ANIMATION_STRING_NAME should be the same value as your animation's xml PerformingAction string.

		Your XML file should have these values:
				<m_Name>PerformingAction</m_Name>
				<m_Type>STRING</m_Type>
				<m_StringValue>ANIMATION_STRING_NAME</m_StringValue>  <--- USE THIS FOR ANIMATION_STRING_NAME

		-------------------------------------------------------------------------------------------------------

		You can optionally erase the Male or Female line in Animations to prevent the framework from using this animation for that
		specific gender.

		Example:
				Animations = {
					Male = "Bob_Stroke_Cock", --- Only men can play this since Female is omitted
				}

		-------------------------------------------------------------------------------------------------------

		Optional: Translation for masturbation acts
			If the ActType is ZomboLewd.Masturbation, make sure to add your english and relevant language to the shared/Translate since the
			ContextMenu needs it to display the correct text.

			Proper format in shared/Translate to display properly:
					ContextMenu_Masturbation_ANIMATION_STRING_NAME = "Text Here"
	]]
	Animations = {
		Male = "ANIMATION_STRING_NAME",
		Female = "ANIMATION_STRING_NAME",
	},
	
	--[[
		TimedDuration specifies how long you want this animation to play during the TimedAction sequences. TimedActions are the green
		progress bar you see on top of your head whenever you do an action that requires "time" to complete. TimedDuration does not
		necessarily equal to the actual animation length (but you can make it so if you like). If TimedDuration is longer than the
		actual animation length itself, the animation will loop (useful if you want to make a looping animation without animating the entire thing)

		If the ActType is not Masturbation (so pretty much 2+ actors), make sure all animations are of the same length when exporting, else
		you risk them desyncing
	]]
	TimedDuration = 300,
	
	--[[
		Boolean values. These only take true or false (yes, with all lowercase).
	]]
	IsConsensual = true, --- Used for external mods to determine consensual / non-consensual. The framework will play all animations, regardless of this setting.
	IsZombieAllowed = true, --- Used to determine if zombies are able to use this animation
}
```

## Modding: Adding Animations (Part 5 - Testing)
That's pretty much it in terms of adding custom animations for ZomboLewd. To test, follow these instructions:

1. If Project Zomboid was already launched while you were adding animations, you must close and reopen it.
2. Recommend turning on Debug mode for Project Zomboid, which you can add -debug to the launch options prior to opening the game.
![](https://i.imgur.com/hn7aYSY.png)
3. Enable your custom animation mod (if it hasn't been enabled already).
4. Enter a scenario or start/load an existing game.
5. If it is a **Masturbation** animation, it should appear in your right-click context menu.
6. If it is an **Intercourse** animation, it should play if you ask an NPC for sex.
7. If you do not have an NPC mod installed, you can install [ModOptions](https://steamcommunity.com/workshop/filedetails/?id=2169435993), pause the game, navigate to Options, there will be a new tab called [Mods]. You can enable ZomboLewd's Debug Mode here.
8. Once ZomboLewd's Debug Mode is enabled, you can spawn an NPC by right-clicking > spawn comfort survivor. Then right-clicking the NPC to ask for sex.

## Modding: Adding Animations (Part 6 - Troubleshooting)
This is an optional section in case your animations are not playing in the game.

1. Animations are not playing / Console is saying "AnimClip not found:"

This means the game could not find your animation file in **media/anims_X/Bob**. If you have added an animation while Project Zomboid was still open, you must restart it. If your animation file ends in **.x**, you may have incorrectly named the animation set. Navigate to **media/anims_X/Bob/YOUR_ANIMATION.x**, and open it with the text editor. **CTRL+F** to open up the text finder, and type in **AnimationSet**. Make sure the AnimationSet matches with your XML's AnimName field.

![](https://i.imgur.com/3hVYeY8.png) 

Save it with the new name, and restart Project Zomboid.

## Modding: Animation Events (Part 1)
**Coming Soon**.

## Modding: ZomboLewd's Programming APIs
For those experienced in Lua, you can tap into the potential of ZomboLewd by allowing it to play animations based on your mod's specifications and usage. We **highly** recommend reading through all of ZomboLewd's coding (as it is open source!) to understand how it works. We included many comments on each part of the code within the framework. However, if you just want to simply play animations, here is the needed functionality to do so.

| Notice |
| :--- |
| These APIs can change without notice as ZomboLewd receives updates. Please look at the relevant threads, Discord, and other related media to determine when and how these APIs were changed. |

Here are some example scripts on how to play basic animations with the framework for your mod.

**Playing a Masturbation / Single Animation on one actor**
```lua
--- In a client script

local ZomboLewd = require("ZomboLewd/ZomboLewd") --- Initialize the framework

local AnimationHandler = ZomboLewd.AnimationHandler --- The animation system we need to play the animations
local Animations = ZomboLewd.Animations --- All preloaded animations in memory
local AnimationUtils = ZomboLewd.AnimationUtils --- Additional functions that optionally can be needed

Events.OnCreatePlayer.Add(function(player)
     local character = getSpecificPlayer(player) --- Get our newly spawned player
     local isFemale = character:isFemale() --- Check if they are a female
  
     local masturbationList = Animations[ZomboLewdActType.Masturbation] --- Get the masturbation list (or a list of your choosing)
     local animationList = AnimationUtils:getZLAnimations(masturbationList, isFemale) --- Filter out the animation list to only include female masturbation
     
     --- Choose a random masturbation animation in the given list!
     local index = ZombRand(1, #animationList)
     local chosenAnimation = animationList[index]
     
     AnimationHandler.PlaySolo(nil, character, chosenAnimation)
end)
```

**Playing a Intercourse / Duo Animation on two actors**
```lua
--- In a client script

local ZomboLewd = require("ZomboLewd/ZomboLewd") --- Initialize the framework

local AnimationHandler = ZomboLewd.AnimationHandler --- The animation system we need to play the animations
local Animations = ZomboLewd.Animations --- All preloaded animations in memory
local AnimationUtils = ZomboLewd.AnimationUtils --- Additional functions that optionally can be needed

Events.OnCreatePlayer.Add(function(player)
     local character = getSpecificPlayer(player) --- Get our newly spawned player
     local isFemale = character:isFemale() --- Check if they are a female

     --- Let's get 1 random NPC / Player / Whatever in the game for the sex lottery LOL
     local chosenTarget = nil
     local targets = getCell():getObjectList()

     for i = targets:size(), 1, -1 do
          local thisTarget = targets:get(i - 1)
          --- Check if this is the relevant NPC / Player
          if instanceof(thisTarget, "IsoPlayer") and thisTarget ~= character then
               chosenTarget = target
          end
     end

     --- Get the intercourse list and filter out the animations according to our preferences
     local isConsensual = true --- Only get consensual animations, omit to get both consensual and non-consensual

     local intercourseList = Animations[ZomboLewdActType.Intercourse]
     local animationList = AnimationUtils:getZLAnimations(intercourseList, isFemale, isConsensual)

     --- Choose random animation as a test
     local index = ZombRand(1, #animationList)
     local chosenAnimation = animationList[index]

     --- The framework will handle alignment and transitions
     AnimationHandler.PlayDuo(nil, character, chosenTarget, chosenAnimation)
end)
```

## Modding: ZomboLewd's Programming APIs - Callbacks
There are certain times you want your mod to be doing something before an animation starts, when the animation starts, during an animation, and when it finally stops. ZomboLewd made it easy to include this functionality.

Take this code for example:
```lua
AnimationHandler.PlaySolo(nil, character, chosenAnimation)
```

We can add additional callbacks by including a callback function table as the last argument.

```lua
AnimationHandler.PlaySolo(nil, character, chosenAnimation, {
     WaitToStart = function()
          --- What happens while the animation is waiting to start?
          --- This happens when the actors are currently doing something else or is walking towards the animation destination
          print("Waiting for animation to start...")
     end,
     Start = function()
          --- What happens when the animation starts?
          print("Animation has started!")
     end,
     Update = function()
          --- What happens during the animation?
          print("Animation currently playing")
     end,
     Stop = function()
          --- What happens when the animation is cancelled?
          --- Usually happens when one of the actors in the animation cancels it by running, interacting, or shoving
          print("This animation got cancelled!")
     end,
     Perform = function()
          --- What happens once the animation successfully finishes?
          --- If the animation plays to full only.
          print("Animation has successfully finished!")
     end
})
```

These callbacks also work for other AnimationHandler.Play functions. In this example, we add it in as the last argument in PlayDuo.

```lua
local disableCancel = false --- Can the actors cancel out of the animation? Only a shove will be able to cancel this.
local disableWalking = true --- Disable the walking to the other actor to play animation. Teleport them instead.

AnimationHandler.PlayDuo(nil, character, target, chosenAnimation, disableCancel, disableWalking, {
     WaitToStart = function()
          --- What happens while the animation is waiting to start?
          --- This happens when the actors are currently doing something else or is walking towards the animation destination
          print("Waiting for animation to start...")
     end,
     Start = function()
          --- What happens when the animation starts?
          print("Animation has started!")
     end,
     Update = function()
          --- What happens during the animation?
          print("Animation currently playing")
     end,
     Stop = function()
          --- What happens when the animation is cancelled?
          --- Usually happens when one of the actors in the animation cancels it by running, interacting, or shoving
          print("This animation got cancelled!")
     end,
     Perform = function()
          --- What happens once the animation successfully finishes?
          --- If the animation plays to full only.
          print("Animation has successfully finished!")
     end
})
```

| Notice |
| :--- |
| Callbacks are activated for **each** actor on the scene, separately. For example, if we use PlayDuo and include a callback table, WaitToStart, Start, Stop, and Perform will be called twice (as each actor is considered their own entity). |
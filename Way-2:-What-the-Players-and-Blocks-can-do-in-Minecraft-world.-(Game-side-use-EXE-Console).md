# Notice: This Stage is only available for Spigot / PaperMC or compatible Server.
There is no method to use those command at game side for Vanilla or Forge server in current.

## Introduction  
4WMC has a stdout redirected Console, can be used to interact with MCS.  
This stage is what Players and Command Blocks can do in Minecraft world.

## First  
We need setup first, go to setup > Management tab, set who has privilege. Use ; to separate.

## How to  
In game, player use /w to himself, and use command prefix.

Example 1. **/w IamPlayer #dir**&nbsp;&nbsp;It will send 'dir' command to EXE console, and it will return whisper to IamPlayer.  
Example 2. **/w IamPlayer $something**&nbsp;&nbsp;It will send 'something' to EXE console, and it will return broadcast in MCS.  
Example 3. **/w IamPlayer &#42;1,,,**&nbsp;&nbsp;It will change 4WMC server statue into PASS mode.  

## Command list  
**#** - Send message to EXE console, and change return default to whisper with sender.  
**$** - Send message to EXE console, and change return default to broadcast in MCS.  
**&#42;0,0,0,0** - 4WMC Wrapper state setting  
Num 1 - set Remote Control Interface.&nbsp;&nbsp;**0=noraml&nbsp;&nbsp;&nbsp;1=PASS&nbsp;&nbsp;&nbsp;2=BUSY**&nbsp;&nbsp;&nbsp;    
Num 2 - set EXE flood way.&nbsp;&nbsp;**0=none&nbsp;&nbsp;&nbsp;1=MC←EXE&nbsp;&nbsp;&nbsp;2=MC→EXE**  
Num 3 - set EXE Back mode.&nbsp;&nbsp;**0=whisper&nbsp;&nbsp;&nbsp;1=say**.  
Num 4 - set Burst mode&nbsp;&nbsp;**0=disable&nbsp;&nbsp;&nbsp;1=enable**.  
You may use null string like 0,1,,1 to pass the setting you don't want to change.

## What is EXE flood way?
If switch to MC←EXE, It's mean all of EXE output will be input to MCS,  
use whisper or broadcast. If switch to MC→EXE, it's will be reverse, all MCS console output  
will be input to EXE Console. Default is none.

1. In MC→EXE mode, you can filter message by setup > Management tab > MC→EXE filter.  
2. EXE all return is no longer available. Only Tilde(~) prefix work. (**[See next stage.](https://github.com/overdoignism/FourthWallMC/wiki/Way-3:-What-the-EXE-Console-can-do-to-Minecraft-world.)**)

## About Command Block
Command Block is workable with 4WMC, but is better with EssentialsX plugin. The plugin make Command Block  
message output on console directly, so 4WMC can see.  
1. In privilege setting, you may check the privilege box, or need to use Command Block with coordinate, e.g. CommandBlock at 13,75,-8 .  
(Watch console message and copy it.)  
2. Command Block whisper is '/w CommandBlock' , do not include coordinate.  

If there is no message come out MCS console form Command Block, try this command:

  /gamerule commandBlockOutput true  
  /gamerule sendCommandFeedback true  

## So, what can we do?
There is nobody want to show dir command in Minecraft console, Some useful script or program code is needed.  
In next stage, **[we will show you a sample in next stage. ](https://github.com/overdoignism/FourthWallMC/wiki/Way-3:-What-the-EXE-Console-can-do-to-Minecraft-world.)**




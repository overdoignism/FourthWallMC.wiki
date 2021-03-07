
## Introduction  
4WMC has a stdout redirected CMD Console, can be used to interact with MCS.  
This stage is what Players and Blocks can do in Minecraft world.

## First  
We need setup first, go to setup > Management tab, set who has privilege. Use ; to separate.

## How to  
In game, player use /w to himself, and use command prefix.

Example 1. **/w IamPlayer #dir** It will send 'dir' command to CMD console, and it will return whisper to IamPlayer.  
Example 2. **/w IamPlayer $something** It will send 'something' to CMD console, and it will return broadcast in MCS.  
Example 3. **/w IamPlayer -1**  It will change 4WMC server statue into PASS mode.  

## Command list  
**#** - Send message to CMD console, and change return default to whisper with sender.  
**$** - Send message to CMD console, and change return default to broadcast in MCS.  
**+0** - Set CMD flood way mode to none.  
**+1** - Set CMD flood way mode to MC←CMD.  
**+2** - Set CMD flood way mode to MC→CMD.  
**-0** - Set Server into normal mode.  
**-1** - Set Server into PASS mode.  
**-2** - Set Server into BUSY mode.  
***0** - Set CMD return default to whisper with sender.  
***1** - Set CMD return default to broadcast in MCS.  
**/0** - Set Burst mode to disable.  
**/1** - Set Burst mode to enable.    

## What is CMD flood way?
If switch to MC←CMD, It's mean all of CMD output will be input to MCS,  
use whisper or broadcast. If switch to MC→CMD, it's will be reverse, all MCS console output  
will be input to CMD Console. Default is none.

1. In MC→CMD mode, you can filter message by setup > Management tab > MC→CMD filter.  
2. CMD all return is no longer available. Only Tilde(~) prefix work. (**[See next stage.](https://github.com/overdoignism/FourthWallMC/wiki/Way-3:-What-the-CMD-Console-can-do-to-Minecraft-world.)**)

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
In next stage, **[we will show you a sample in next stage. ](https://github.com/overdoignism/FourthWallMC/wiki/Way-3:-What-the-CMD-Console-can-do-to-Minecraft-world.)**




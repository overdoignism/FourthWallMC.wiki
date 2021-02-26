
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
**+0** - Set CMD flood way mode to MC←CMD.  
**+1** - Set CMD flood way mode to MC→CMD.  
**-0** - Set Server into normal mode.  
**-1** - Set Server into PASS mode.  
**-2** - Set Server into BUSY mode.  
***0** - Set CMD return default to whisper with sender.  
***1** - Set CMD return default to broadcast in MCS.  

## OK, What is CMD flood way?
In default, CMD flood way mode is MC←CMD. It's mean all of CMD output will be input to MCS,  
use whisper or broadcast. If change to MC→CMD, it's will be reverse, all MCS console output  
will be input to CMD Console.

1. In MC→CMD mode, you can filter message by setup > Management tab > MC→CMD filter.  
2. CMD return is no longer available. Only Apostrophe(') work. (See way 3)

## About Command Block
Command Block is workable with 4WMC, but need EssentialsX plugin. The plugin make Command Block  
message on console, so 4WMC can see.  
1. In privilege setting, you need to put Command Block with coordinate, like Command Block at 13,75,-8 .  
(Watch console message and copy it.)  
2. Command Block whisper is '/w Command Block' , do not include coordinate.

**OK** - It's mean It has been executed.  
**BAD** - The password or format or command is incorrect.  
**ON** - The MCS is on, all thing normal. Return by info1.  
**NOT-ON** - This operation need when MCS is ON.  
**OFF** - The MCS is off. Return by info1.  
**NOT-OFF** - This operation need when MCS is Off.  
**PASS** - Tell you should pass this task.  
**BUSY** - Server is busy, please hold on.  
**NEED-SETUP** - Launch fail, please setup first.  
**ERROR** - Something error.  

## Application example: BackupServerSample.ps1
We have a PowerShell script named "BackupServeSample.ps1", It do that things:  
1. Test MCS state. If MCS is off, just backup.  
2. Broadcast in MCS 4 times, we will shutdown.  
3. Shutdown MCS and wait.  
4. Start Backup and wait.  
5. Restart MCS.  
6. If anytime received a PASS message, the task will discontinue.

For further information, or you want edit it, you may open the ps1 file with any text editor (like Notepad).  
BTW, you can use any type programming language to do the same things.

#### Note:  
1. Keep "ConnectServer.ps1" with "BackupServeSample.ps1" in same folder.  
2. ps1 file won't be launch with double click. The simple way is use command "powershell -file what.ps1".  
 (You may write a bat file)  
3. You may sending non-Latin text via PowerShell, just save ps1 in BOM UTF-8 format.  
But only the OS supported language can work correctly. (Limited by console stdout.)  

## Note
Because the communication has no encrypted, we recommend do not use it over internet.  
(Use it in local, trusted LAN, or use a VPN)


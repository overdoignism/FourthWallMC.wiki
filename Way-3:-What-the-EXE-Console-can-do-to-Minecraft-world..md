
## Following the previous stage  
CMD Console can injection MCS command.  
setup > Management tab > CMD side... check it.

Than, any text line form CMD console with prefix ~ (Tilde, U+007E) will become server command. 

## Command list  
**~xxxx..** - Send xxxx.. command to MCS.  
**&#126;+gt(etc.),xxxx..** Get world information command.  
**&#126;&#42;0,0,0,0** - 4WMC Wrapper state setting  
Num 1 - set Remote Control Interface.&nbsp;&nbsp;**0=noraml&nbsp;&nbsp;&nbsp;1=PASS&nbsp;&nbsp;&nbsp;2=BUSY**&nbsp;&nbsp;&nbsp;    
Num 2 - set EXE flood way.&nbsp;&nbsp;**0=none&nbsp;&nbsp;&nbsp;1=MC←EXE&nbsp;&nbsp;&nbsp;2=MC→EXE**  
Num 3 - set EXE Back mode.&nbsp;&nbsp;**0=whisper&nbsp;&nbsp;&nbsp;1=say**.  
Num 4 - set Burst mode&nbsp;&nbsp;**0=disable&nbsp;&nbsp;&nbsp;1=enable**.  
You may use null string like 0,1,,1 to pass the setting you don't want to change.  

## Get world information command
In EXE Console, we also can get world information via command,  
The format is _**&#126;+gt,xxxx..**_ Get world information command.  

**gt** - Get tickets. Only need the world name.  
The format looks like this: _**&#126;+gt,overworld**_  
**gl/gb** - Get locate/locatebiome.  
The format looks like this: _**&#126;+gl,positioned 500 100 500,the_nether,bastion_remnant**_  
Yes, there are 3 parts,  
_"positioned 500 100 500"_ - Position. You may use "as playerID, please refer the Minecraft execute command.  
_"the_nether"_ - World name. You may leave it null if not use. (use ,, to leave null)  
_"bastion_remnant"_ - what you finding. Please refer to Minecraft ID.  
The return value is a string like "5,~,-26,300" it's mean "x,y,z,distances". If return "-1" or other value means command fault.

## Raw read command (Advanced features)
You can send a command to server and set a filter to read back.  
The command use as it:&nbsp;&nbsp; **_~+rr,filter1;filter2;fail filter;command_**  
ex. _rr,following entity;playerID;No entity was found;execute run data get entity playerID get entity playerID_  
_"following entity"_ filter condition 1,  
_"playerID"_ and filter condition 2, combine 1 & 2 will get return value. If not use, leave it is OK (use ;;).  
_"No entity was found"_ fail condition, Return fail immediately. (Return -4)  
_"execute run data get entity playerID get entity playerID"_ the command send to MCS.  
Error return value: **-1:** Not found. **-2:** Busy **-3:** Pass or error **-4:** Fail immediately **-5:** Command format bad. 


## Data get command (NBT) (Advanced features)
**db** - Mean data get block mode.  
**de** - Mean data get entity mode.  
The command use as it: _**&#126;+db,xxxx..**_  
ex1. &#126;+de,data get entity playerID  
ex2. &#126;+db,execute at playID run data get block ~ ~ ~  
You need to use complete server command, the de/db is only used for filter the return message.  
The return value is also complete, you need parse by your method.

## Application example: MakeBridege.ps1
We have a PowerShell script named "MakeBridege.ps1".

It do that things:  
1. Create a bridge in game world.  
2. You can choose the direction, length, and make as tunnel.  
3. Into Burst mode before start, and use MCS command 'gamerule sendCommandFeedback false'   
to avoid annoying message. 

How to:
1. Check the ID has privilege, CMD side checkbox is checked.
2. In game, you may test where you are stay.  Use /w yourID #dir , and switch to the correct one.
3. Press F3, note the X Y Z and toward.
4. An example:

**/w yourID #PowerShell -file MakeBridge.ps1 -x -16 -y 73 -z -199 -toward E -length 100 -MakeTunnel YES**

&nbsp;&nbsp;Replace to your setting, that's all. You should see a bridge is creating.

For further information, or you want edit it, you may open the ps1 file with any text editor (like Notepad).  
BTW, you can use any type programming language to do the same things.

#### Note:  
1. The simple way is use command "powershell -file what.ps1". (You may write into a bat file.)  
2. You may sending non-Latin text via PowerShell, just save ps1 in BOM UTF-8 format.  
But only the OS supported language can work correctly. (Limited by console stdout.)  

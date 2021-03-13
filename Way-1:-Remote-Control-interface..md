
## Introduction  
4WMC has a TCP/IP socket for remote control, using the UTF8 encoded text to connect.

## The format  
**_password,type,content_**  
1. password: The password which you set in setup tab 2.  
2. type:  
'**cm**' mean command (See below).  
'**in**' mean MCS console command.  
'**sy**' mean say in MCS (Ignore PASS state).  
'**ss**' mean Change the 4WMC wrapper state.  
'**gt**' mean get ticks of game. (above v0.73).  
'**gl**' mean get locate. (above v0.75).  
'**gb**' mean get locatebiome. (above v0.75).  
'**db/de**' mean data get command (above v0.76).

3. content: the content.

Example 1. **pass123,cm,start**  It's use a password 'pass123', and use command 'start'.  
Example 2. **theword,in,w user01 nice!**  It' use a password 'theword', and execute command 'w user01 nice!' in MCS.  
Example 3. **5678,sy,Everyone hello**  It' use a password '5678', and say 'hello' to every one.  

## Settings  
There are 2 simple settings, Port and Password, in setup > Management setting tab.

## Command list  
The format looks like this: _**password,cm,start**_  
**start** - Start MCS.  
**backup** - Backup MCS. It's need MCS stopped.  
**info1** - Get the server state.  
**kill** - Force MCS stop. Don't use it when normal.  

## 4WMC Wrapper state setting
The format looks like this: _**password,ss,0,0,0,1**_  
Num 1 - set Remote Control Interface.&nbsp;&nbsp;**0=noraml&nbsp;&nbsp;&nbsp;1=PASS&nbsp;&nbsp;&nbsp;2=BUSY**&nbsp;&nbsp;&nbsp;  
*note: If setting to 1 or 2, you can't go back via this command.  
Num 2 - set EXE flood way.&nbsp;&nbsp;**0=none&nbsp;&nbsp;&nbsp;1=MC←EXE&nbsp;&nbsp;&nbsp;2=MC→EXE**  
Num 3 - set EXE Back mode.&nbsp;&nbsp;**0=whisper&nbsp;&nbsp;&nbsp;1=say**.  
Num 4 - set Burst mode&nbsp;&nbsp;**0=disable&nbsp;&nbsp;&nbsp;1=enable**.  
You may use null string like 0,1,,1 to pass the setting you don't want to change.

## Common Return value list  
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

## Get world infomation command
**gt** - Get tickets. Only need the world name.  
The format looks like this: _**password,gt,overworld**_  
**gl/gb** - Get locate/locatebiome.  
The format looks like this: _**password,gl,positioned 500 100 500,the_nether,bastion_remnant**_  
Yes, there are 3 parts,  
_"positioned 500 100 500"_ - Position. You may use "as playerID, please refer the Minecraft execute command.  
_"the_nether"_ - World name. You may leave it null if not use. (use ,, to leave null)  
_"bastion_remnant"_ - what you finding. Please refer to Minecraft ID.  
The return value is a string like "5,~,-26,300" it's mean "x,y,z,distances". If return "-1" or other value means command fault.

## Data get command (NBT) (Advanced features)
**db** - Mean data get block mode.  
**de** - Mean data get entity mode.  
The command use as it: **_password,de,server command_**  
ex1. password,de,data get entity playerID  
ex2. password,db,execute at playID run data get block ~ ~ ~  
You need to use complete server command, the de/db is only used for filter the return message.  
The return value is also complete, you need parse by your method.

## Application example: BackupServerSample.ps1  
#### We have a PowerShell script named "BackupServeSample.ps1", It do that things:  
1. Test MCS state. If MCS is off, just backup.  
2. Broadcast in MCS 4 times, we will shutdown.  
3. Shutdown MCS and wait.  
4. Start Backup and wait.  
5. Restart MCS.  

If anytime received a PASS message, the task will discontinue.  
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


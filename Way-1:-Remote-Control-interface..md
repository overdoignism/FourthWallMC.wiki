
## Introduction  
4WMC has a TCP/IP socket for remote control, using the UTF8 encoded text to connect.

## The format  
**_password,type,content_**  
1. password: The password which you set in setup tab 2.  
2. type:  
'**cm**' mean command (See below).  
'**in**' mean MCS console command.  
'**sy**' mean say in MCS (Ignore PASS state).  
'**gt**' mean get ticks of game. (above v0.73).  

3. content: the content.

Example 1. **pass123,cm,start**  It's use a password 'pass123', and use command 'start'.  
Example 2. **theword,in,w user01 nice!**  It' use a password 'theword', and execute command 'w user01 nice!' in MCS.  
Example 3. **5678,sy,Everyone hello**  It' use a password '5678', and say 'hello' to every one.  

## Settings  
There are 2 simple settings, Port and Password, in setup > Management setting tab.

## Command list  
**start** - Start MCS.  
**backup** - Backup MCS. It's need MCS stopped.  
**info1** - Get the server state.
**kill** - Force MCS stop. Don't use it when normal.  
**+0** - Set CMD flood way mode to none.  
**+1** - Set CMD flood way mode to MC←CMD.  
**+2** - Set CMD flood way mode to MC→CMD.  
***0** - Set CMD Back mode to 'whisper'.  
***1** - Set CMD Back mode to 'say'.  
**/0** - Set Burst mode to disable.  
**/1** - Set Burst mode to enable.  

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

## Get ticks
When using gt, the format is "gt,world-name"  
Because the different server has different behavior, so you need to check the world-name is correct.  
"overworld", "the_end", "the_nether" are for normal case.  
"world-name", "world-name_nether", "world-name_the_end" are for EssentialsX Pluging server. (execute in is unchange).  
The return is ticks in string, if you got "-1", mean something incorrect.  
BTW, the detect method is also different if you installed an EssentialsX Plugin. I make it auto detected.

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


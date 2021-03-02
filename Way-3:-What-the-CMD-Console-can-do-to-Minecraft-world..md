
## Following the previous stage  
CMD Console can injection MCS command.  
setup > Management tab > CMD side... check it.

Than, any text line form CMD console with prefix ~ (Tilde, U+007E) will become server command. 

## Command list  
**~xxxx..** - Send xxxx.. command to MCS.  
**~+0** - Set CMD flood way mode to none.  
**~+1** - Set CMD flood way mode to MC←CMD.  
**~+2** - Set CMD flood way mode to MC→CMD.  
**~-0** - Set Server into normal mode.  
**~-1** - Set Server into PASS mode.  
**~-2** - Set Server into BUSY mode.  
**&#126;&#42;0** - Set CMD return default to whisper with sender.  
**&#126;&#42;1** - Set CMD return default to broadcast in MCS.  
**~/0** - Set Burst mode to disable.  
**~/1** - Set Burst mode to enable.  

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

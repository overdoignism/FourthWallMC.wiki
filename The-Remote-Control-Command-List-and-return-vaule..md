## The command list:  
**start** - Start MCS.  
**backup** - Backup MCS. It's need MCS stopped.  
**info1** - Get the server state.
**kill** - Force MCS stop. Don't use it when normal.  
**+0** - Set CMD flood way mode to MC←CMD.  
**+1** - Set CMD flood way mode to MC→CMD.  
***0** - Set CMD Back mode to 'whisper'.  
***1** - Set CMD Back mode to 'say'.  

## The return value list:  
**OK** - It's mean It has been executed.  
**BAD** - The password or format or command is incorrect.  
**ON** - The MCS is on, all thing normal. Return by info1.  
**NOT-ON** - This operation need when MCS is ON.  
**OFF** - The MCS is off. Return by info1.  
**NOT-OFF** - This operation need when MCS is Off.  
**PASS** - Tell you should pass this task.  
**BUSY** - Server is busy, please hold on.  
**NEED SETUP** - Launch fail, please setup first.  
**ERROR** - Something error.  
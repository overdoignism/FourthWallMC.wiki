# English help 

Thanks for using FourthWallMC (Abbreviated below 4WMC). As the name, like the 4th wall, but it has window.

## Concept

4WMC redirected the stdout, so everyone can write some simple script/code to interactive with Minecraft via 4WMC.
( C/C++, Java, Python, Perl, .NET framework(C#/VB.NET/PowerShell), even VB script...)

## Begin to use

1. You need a workable Minecraft server (Abbreviated below MCS) first, 4WMC is NOT a one-click software, or something lazy tool. 
2. Copy the executable files into a folder where you want place. (Make a sub folder under server folder is recommended.)
3. Run, and click setup. Fill the setting in first tab.

For example, assume it's your MCS launch command:  Java(A) -Xmx1024M -Xms1024M -XX:+UseG1GC(B) -jar(C) server.jar(D) nogui(E)  
Use Browse button to find (A) and (D), fill (B) into JVM launch parameter, fill (E) into MC server launch parameter. (C) is not needed.

4. After save, you can start the MC server. That's all beginning.

## Status

4WMC has 4 class status. They are:

1. **MCS status.** They were **ON, BUSY, OFF**. Not difficult to understand.
2. **Remote Control Server (RCS) status**. They were **ON, OFF, ERROR, BUSY, PASS**  
ON, OFF, ERROR - ON mean connectable.  
BUSY - MCS busy, or manually busy.  
PASS - Tell the scheduled task canceled at this time.  
3. **CMD flood way mode.** There are 2 way, MC→CMD or MC←CMD. Explained later.
4. **CMD Back mode.** When MC←CMD, using say or whisper. Explained later.

## The window of wall 1: Remote control interface.

4WMC has a TCP/IP socket for remote control, using the UTF8 encoded text to connect.

**The format is: password,type,content**

1. password: The password which you set in setup tab 2.  
2. type: '**cm**' mean command (see list). '**in**' mean MCS console command, '**sy**' mean say in MCS (Ignore PASS state).  
3. content: the content.

Example 1. **pass123,cm,start**  It's use a password 'pass123', and use command 'start'.  
Example 2. **theword,in,w user01 nice!**  It' use a password 'theword', and execute command 'w user01 nice!' in MCS.  
Example 3. **5678,sy,Everyone hello**  It' use a password '5678', and say 'hello' to every one.  

### Command List

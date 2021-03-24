# Help 

Thanks for using FourthWallMC (Abbreviated below 4WMC), it's a Minecraft Server wrapper, not plugin/mod/crack.  
As the name, like the 4th wall, but it has window.

## About and claim  

It's an open source software, licensed with LGPL V3. Developed by [**overdoingism Lab.**](https://overdoingism.blogspot.com/p/blog-page.html)  
Author HAS NO ANY RESPONSIBILITY AND WARRANTY for your using result.  
English is not my native language, if something wrong, sorry for that.

## Concept

4WMC redirected the stdout, so everyone can write some simple script/code to interactive with Minecraft via 4WMC.  
( C/C++, Java, Python, Perl, .NET framework(C#/VB.NET/PowerShell), even VB script...)

## Before Start

We have some sample script wrote in PowerShell, if you need actual use it, need the right to access.
Please download the 'FirstTime.bat' and run it with admin privileges, you should get "CurrentUser RemoteSigned".

If you have any doubts, please refer to: **[Link](https://stackoverflow.com/questions/10635/why-are-my-powershell-scripts-not-running)**

## Basic system requirements

Windows 7 x64 or higher, with .NET framework 4.6 installed.  
Please reserve 300MB RAM above for 4WMC.



## Begin to use

1. You need a workable Minecraft server (Abbreviated below MCS) first, 4WMC is NOT a one-click software or lazy tool. 
2. Copy the executable files into a folder where you want place. (Make a sub folder under server folder is recommended.)
3. Run, and click Help & About, Check Agree, than click setup. Fill the setting in first tab.  
For example, assume it's your MCS launch command:  Java(A) -Xmx1024M -Xms1024M(B) -jar(C) server.jar(D) nogui(E)  
Use Browse button to find (A) and (D), fill (B) into JVM launch parameter, fill (E) into MC server launch parameter. (C) is unneeded.  
(BTW, Because 4WMC replaced the original Console, so 'nogui' should not use until everything is OK.)  
4. After save, you can try start the MCS. That's all beginning.

# **Import**
**This page will be a lot modify in the future.**  
**Some new updates are not put on, but this page is too simple to easy use.**  
**We are finding ways to fix.**

## Status  

4WMC has 5 class status. They are:

1. **MCS status.** They were **ON, BUSY, OFF**. Not difficult to understand.
2. **Remote Control Server (RCS) status**. They were **ON, OFF, ERROR, BUSY, PASS**  
ON, OFF, ERROR - ON mean connectable.  
BUSY - MCS busy, or manually busy.  
PASS - Tell the scheduled task canceled at this time.  
3. **CMD flood way mode.** There are 2 way, MC→CMD or MC←CMD. Explained later.
4. **CMD Back mode.** When MC←CMD, using MCS command say or whisper. Explained later.  
5. **Burst mode.** It will cancel to show up messages, creating speed will be significantly increased.

## How to use

The window of wall - Ways to in and out Minecraft world.  
### [Way 1: Remote Control interface.](https://github.com/overdoignism/FourthWallMC/wiki/Way-1:-Remote-Control-interface.)  
### [Way 2: What the Players and Blocks can do in Minecraft world.](https://github.com/overdoignism/FourthWallMC/wiki/Way-2:-What-the-Players-and-Blocks-can-do-in-Minecraft-world.-(Game-side-use-CMD-Console))  
### [Way 3: What the CMD Console can do to Minecraft world. (Following the previous stage)](https://github.com/overdoignism/FourthWallMC/wiki/Way-3:-What-the-CMD-Console-can-do-to-Minecraft-world.)  
### [Way 4: Use Serial port.](https://github.com/overdoignism/FourthWallMC/wiki/Way-4:-Use-Serial-port.)

## Others and trivia

1. setup > Backup tab, so simple, you're on your own please.
2. Put a font file called 'FontToLoad.otf' with 4WMC, it will be load to console font. Recommend use monotype font.
3. Maybe some function will be add-on in the future, like MCS fail alert, more auto functions etc.  
4. Yes, I know, I know, it's dirty code, copy-paste code, bad paradigm code, VB.NET is shit, nonsense, blah blah,  
sorry for that. Still thanks to google.
5. The fully test is not done (when I wrote), but I really need take a rest and go back my MC world.  
Until now I only got 3 diamonds in my MC life.  
6. Mem means whole JVM usage, not MCS in JVM.  
7. If you are using RCON, it's no conflict.

## Report problem

If it has bug, You may send an e-mail to [me](overdoingism@gmail.com).  
(But don't ask any 'how to' , please.)
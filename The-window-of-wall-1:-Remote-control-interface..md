
### Introduction  
4WMC has a TCP/IP socket for remote control, using the UTF8 encoded text to connect.

### The format  
**_password,type,content_**  
1. password: The password which you set in setup tab 2.  
2. type: '**cm**' mean command ([See list.](https://github.com/overdoignism/FourthWallMC/wiki/The-Remote-Control-Command-List-and-return-vaule.)). '**in**' mean MCS console command, '**sy**' mean say in MCS (Ignore PASS state).  
3. content: the content.

Example 1. **pass123,cm,start**  It's use a password 'pass123', and use command 'start'.  
Example 2. **theword,in,w user01 nice!**  It' use a password 'theword', and execute command 'w user01 nice!' in MCS.  
Example 3. **5678,sy,Everyone hello**  It' use a password '5678', and say 'hello' to every one.  

### Command List and return vaule.
[See list.](https://github.com/overdoignism/FourthWallMC/wiki/The-Remote-Control-Command-List-and-return-vaule.)

### Application example
We have a PowerShell script named "BackupServeSample.ps1", 


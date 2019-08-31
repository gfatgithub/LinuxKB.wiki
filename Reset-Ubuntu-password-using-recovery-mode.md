1. Reboot into recovery mode by holding down the ***Shift*** key
2. In the *GRU menu*, select ****Advanced option for Ubuntu***

![GRU menu](https://github.com/gfatgithub/images/blob/master/GRUMenu.PNG)

3. Select ***(Recovery mode)***

![Recovery mode](https://github.com/gfatgithub/images/blob/master/GRUMenu2.PNG)

4. In the *recovery* menu, select ***Drop to root shell prompt***

![Drop to root shell prompt](https://github.com/gfatgithub/images/blob/master/DropToRootShellPrompt.PNG)

5. Press *Enter*

![Enter](https://github.com/gfatgithub/images/blob/master/PressEnter.PNG)

6. Remount the root using ***[mount](https://www.unix.com/man-page/linux/1/mount/)*** command

```bash
 mount -rw -o remount / 
```

![Remount](https://github.com/gfatgithub/images/blob/master/Remount.PNG)

7. If you forgot the user name, use ***[ls](https://www.unix.com/man-page/linux/1/ls/)*** to list users; otherwise, move to 8

```bash
 ls /home 
```


8. use ***[passwd](https://www.unix.com/man-page/linux/1/passwd/)*** to change the user's password 

```bash
 passwd <user name here> 
```
 
![passwd](https://github.com/gfatgithub/images/blob/master/passwd.PNG)

9. Enter new password
 
![newpasswd](https://github.com/gfatgithub/images/blob/master/newpasswd.PNG)

10. then ***[exit](https://www.unix.com/man-page/linux/1/exit/)***  

```bash
 exit 
```
 
![passwd](https://github.com/gfatgithub/images/blob/master/exit.PNG)

11. In the *recovery* menu, select ***Resume normal boot***

![resume](https://github.com/gfatgithub/images/blob/master/resume.PNG)

12. Acknowledge the message by clicking ***ok***

![ok](https://github.com/gfatgithub/images/blob/master/recoverymessage.PNG)

***The end***

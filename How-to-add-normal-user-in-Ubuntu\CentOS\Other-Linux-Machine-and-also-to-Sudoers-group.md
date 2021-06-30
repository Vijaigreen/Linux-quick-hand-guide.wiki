Login into your server as Root user.
```
local# ssh root@<ip_address>
```

Add a new user to your server.
```
# adduser username1
```

It will promptly you to enter new password for your username1
```
Enter new UNIX password:
Retype new UNIX password: 
```

Now, password updated successfully. you have to give new values or press Enter for the default
```
   Full Name []:
   Room Number []:
   Work Phone []:
   Home Phone []:
   Other[]:
Is the information correct? [Y/n]:Y
```

That's all it is done. Now, logout and login in back with the newly created user.


If you want to add this newly created usernam1 into Sudoers group. so, you can execute root privilege command.

```
# usermod -aG sudo username1
```

To ensure the new user has sudo privileges, run the whoami command.
```
# sudo whoami
[sudo] password for username1:
```
output:
```
root
```







 









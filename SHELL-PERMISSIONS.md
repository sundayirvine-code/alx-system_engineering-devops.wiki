Permissions in a shell environment refer to the rights and access levels of users and groups to perform various operations on files and directories.  
These operations include reading, writing, executing, and modifying files among others.   
The permissions are set using the `chmod` command and are represented as a combination of letters `rwx` and the numbers `0-7`.  
Unix-like operating systems are both `multitasking` and `multiuser`. While a desktop or laptop computer only has one keyboard and monitor, it can still be used by more than one user. For example, if the computer is attached to a network, or the Internet, remote users can log in via `ssh` (secure shell).  
In order to make this practical, a method had to be devised to protect the users from each other. After all, we wouldn't want the actions of one user to crash the computer, nor would we allow one user to interfere with the files belonging to another user.  
Commands used include:  
- `chmod` - modify file access rights
- `su` - temporarily become the superuser
- `sudo` - temporarily become the superuser
- `chown` - change file ownership
- `chgrp` - change a file's group ownership

### FILE PERMISSIONS  
On a Linux system, each file and directory is assigned access rights for the owner of the file, the members of a group of related users, and everybody else.    
To see the permission settings for a file, we can use the `ls` command with the `-l` option.  
Rights can be assigned to read a file, to write a file, and to execute a file (i.e., run the file as a program).  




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

![perm](https://user-images.githubusercontent.com/86722164/216841999-845805e7-e999-4322-b906-72b12314a308.PNG)  

#### `chmod`  
The `chmod` command is used to change the permissions of a file or directory. It stands for "change mode" and allows the owner of a file or directory to control who can access and perform operations on it.  
The permissions can be specified using either symbolic or numeric(octal notation) modes.   
The symbolic mode uses letters to represent read `(r)`, write `(w)`, and execute `(x)` permissions, while the numeric mode uses a three-digit number to represent these permissions.   
To use it, we specify the desired permission settings and the file or files that we wish to modify.  

##### Octal Notation  
It is easy to think of the permission settings as a series of bits.  
A 1 represents a permission is allowed and a 0 represents a restriction.  
A combination of this bits can be converted to decimal form.  
Example:    
```
rwx rwx rwx
111 111 111 - bits
 7   7   7  - decimal

rw- rw- rw-
110 110 110 -bits
 6   6   6  - decimal
```  

`rwx` = `111` = `7` - Read, write and execute  
`rw-` = `110` = `6` - Read and write  
`r-x` = `101` = `5` - Read and execute  
`r--` = `100` = `4` - Read only  
`-wx` = `011` = `3` - Write and Execute    
`-w-` = `010` = `2` - Write only  
`--x` = `001` = `1` - Execute only  
`---` = `000` = `0` - No permission  

If we wanted to set `some_file` to have read and write permission for the owner, but wanted to keep the file private from others, we would:  
```
chmod 600 some_file
```  
##### Directory Permissions  
The `chmod` command can also be used to control the access permissions for directories. Again, we can use the octal notation to set permissions, but the meaning of the `r`, `w`, and `x` attributes is different:  
- `r` - Allows the contents of the directory to be listed if the `x` attribute is also set.
- `w` - Allows files within the directory to be created, deleted, or renamed if the `x` attribute is also set.
- `x` - Allows a directory to be entered i.e. `cd dir`.  
Here are some useful settings for directories:  
  
| Value  | Meaning |
| ------------- | ------------- |
| 777 |`rwxrwxrwx`. No restrictions on permissions. Anybody may list files, create new files in the directory and delete files in the directory. Generally not a good setting.  |
| 755  | `rwxr-xr-x` The directory owner has full access. All others may list the directory, but cannot create files nor delete them. This setting is common for directories that you wish to share with other users.  |
| 700  | `rwx------`. The directory owner has full access. Nobody else has any rights. This setting is useful for directories that only the owner may use and must be kept private from others.  |




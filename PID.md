P.I.D - Process IDentification number.  
Its an identification number that is automatically assigned to each process when it is created on a Unix-like operating system.  
A process is an executing instance of a program. Each process is guaranteed a unique PID, which is always a non-negative integer.  
The process `init` is the only process that will always have the same PID on any session and on any system and that PID is 1.  
This is because `init` is always the first process on the system and is an ancestor of all other processes.  
A very large PID does not necessarily mean that there anywhere near that many processes on a system. This is because PIDs are not immediately reused in order to reduce possible errors.  
The default maximum value of a PID is 32, 767. Thus is essentially the maximum number of processes that can exist simultaneously on a system. Although this may be sufficient for a small system, large servers may require many more processes.  
The lower the maximum value, the faster the the values will wrap around, meaning that lower values do not necessarily indicate processes that stated earlier.  
The `pid_max` file specifies the value at which PIDs wrap around. (The value in this file is 1 greater than the maximum PID). It has a default value of 32, 768 but it can be set up to approximatley 4 million.  
The amount of processes is only affected by the physical memory available i.e. RAM.  
The PIDs of the processes currently running on the system can be found by using the `ps` command or the `pstree` command.(which shows the process names and PIDs in a tree diagram). The `top` command also shows the PIDs of of currently running processes along with other information about them, but it differs in that it continuously updates the information.  
The `pidof` command provides the PID of a program whose name is passed  as an argument.  
The PID is needed to terminate a frozen or otherwise misbehaving program with the `kill` command. This command makes it possible to end a program that cannot otherwise be stopped except by rebooting the system, and it is thus an important element in the stability and robustness of Unix-like operating systems.  
Information on current processes is stored in the `/proc` filesystem. This filesystem contains kernel data that changes in real time. It is easy to extract information out of them using commands such as `cat`.  
Listing the contents of `/proc` with the `ls` command as follows will show numerous directories whose names consist of only numbers.  
```
ls /proc | less
```
There is a numbered directory in `/proc` corresponding to each PID currently on the system. Each of the directories contains several standard files containing information about the process.  
Example:
The file `cmdline` contains the name of the command along with any options and arguments that the process was started with, and it can easily be read with the `cat` or `head` command.  
The `cmdline` file for PID 1 can be read as follows:  
```
cat /proc/1/cmdline
```
On most systems, it will be necessary to use the root i.e. administrative account, which can be accessed by using the `su` (substitute user) command to read files in the `/proc` directory.  
More extensive information can be found about any PID and the process it represents by reading the PID's `status` file.  
```
cat /proc/1/status
```
 
### TYPES OF PROCESSES  
- Foreground Processes: depend on the user input. also referred to as interactive processes.  
- Background processes: run independently from the user. also referred to as non-interactive or automatic processes.  

### PROCESS STATES  
A process in Linux can go through different states after it is created and before it is terminated.  
1. Running: A process in running state means that it is running or it’s ready to run.
2. Sleeping: The process is in a sleeping state when it is waiting for a resource to be available.
   - Uninterruptible sleep: A process in Interruptible sleep will wakeup to handle signals
   - Interruptible sleep: A process in Interruptible sleep will not wakeup to handle signals
3. Stopped: A process enters a stopped state when it receives a stop signal.
4. Zombie: Zombie state is when a process is dead but the entry for the process is still present in the table.  

### COMMANDS USED FOR PROCESS MANAGEMENT  
There are two commands available in Linux to track running processes. These two commands are `Top` and `Ps`.  
1. TOP  
used to tack running processes on your machine.  
```
top
```  
Top command displays a list of processes that are running in real-time along with their memory and CPU usage.  
Columns:  
- PID: Unique Process ID given to each process.
- User: Username of the process owner.
- PR: Priority given to a process while scheduling.
- NI: ‘nice’ value of a process.
- VIRT: Amount of virtual memory used by a process.
- RES: Amount of physical memory used by a process.
- SHR: Amount of memory shared with other processes.
- S: state of the process
- ‘D’ = uninterruptible sleep
- ‘R’ = running
- ‘S’ = sleeping
- ‘T’ = traced or stopped
- ‘Z’ = zombie
- %CPU: Percentage of CPU used by the process.
- %MEM; Percentage of RAM used by the process.
- TIME+: Total CPU time consumed by the process.
- Command: Command used to activate the process.  

To quit press `q`  

### 2. PS  
Short for Process Status.  
It displays the currently-running processes. However, unlike the top command, the output generated is not in realtime.  

```
ps
```

- PID: process ID
- TTY: terminal type
- TIME: total time the process has been running
- CMD: name of the command that launches the process  

To get more information using `ps` command use:  

```
ps -u
```  

Here:
- %CPU: represents the amount of computing power the process is taking.
- %MEM: represents the amount of memory the process is taking up.
- STAT: represents process state.  

While `ps` command only displays the processes that are currently running, you can also use it to list all the processes.  

```
ps -A
```  
This command lists even those processes that are currently not running.  

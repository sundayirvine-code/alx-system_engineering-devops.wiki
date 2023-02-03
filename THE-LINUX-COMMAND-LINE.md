### INTRO  
The graphical user interface makes easy tasks easy, while the command line interface makes difficult tasks possible.  
The command line is also called the terminal. It is a text based interface for interacting with the system.  
It allows the users to perform various tasks such as navigating the file system, running programs, and managing files by entering commands.   
Linux is modelled after the Unix family of operating systems.  
The average Linux system has literally thousands of programs you can employ on the command line.  

### THE SHELL  
 This is a program that takes keyboard commands ad passes them to the operating system to carry out. 
Almost all Linux distributions supply a shell program from the GNU project called `bash`. (Bourne-Again-SHell).  
Bash is an enhanced replacement of `sh`, the original Unix shell program written by Steve Bourne. 
 
#### Terminal Emulators  
A terminal emulator is a program that allows a user to interact with the command line shell of an operating system such as Linux, through a graphical user interface (GUI).  
Terminal emulators provide features such as multiple tabs, customizable color schemes, and the ability to copy and paste.  
Some porpular terminal emulators for Linux include:  
- Gnome Terminal
- Konsole
- xterm,
- Terminator
- Tilix

The shell prompt is the character or strings of characters displayed by the shell to indicate it's ready to accept commands. It usually shows the current user, hostname, and current working directory.  

```
username@hostname:~$ 
```  
If the first character of the prompt is a pound sign `#` rather than a dollar sign `$`, the terminal session has superuser privileges. This means we are either logged in as the root user or we have selected a terminal emulator that provides superuser (administrative) privileges.  
The prompt can be customized by changing environment variables like PS1(for bash shell) in the shell profile configuration.  
Follow the steps below:  
1. Open the sell profile configuration file  
   ```
   nano ~/.bashrc
   ```  
2. Add the following line to the file  
   ```
   export PS1="<new_prompt_string>"
   ``` 
   Where `<new_prompt_string>` is the string you want to use as your 
   prompt. For example, to change the prompt to display the current 
   directory, you can use the following line:  
   ```
   export PS1="\w $ "
   ```  
3. Save and close file by pressing `Ctrl + X` to exit the `nano` text editor, then pressing `Y` to confirm that you want to save the changes, and finally pressing `Enter` to save the file with its current name.  
4. Reload the shell profile by running the following command:  
   ```
   source ~/.bashrc
   ```  
5. The new prompt should now be displayed in the terminal.   

Note: The format of the prompt string is specified using special escape sequences, such as \w for the current working directory, \u for the username, etc.  

In the Linux terminal, you can move the cursor in the command line using the following keyboard shortcuts:

#### Keyboard Shortcuts

- `Left arrow` - Move the cursor one character to the left.
- `Right arrow` - Move the cursor one character to the right.
- `Ctrl + A` or `Home` - Move the cursor to the beginning of the line.
- `Ctrl + E` or `End` - Move the cursor to the end of the line.
- `Ctrl + U` - Delete the text from the cursor to the beginning of the 
   line.
- `Ctrl + K` - Delete the text from the cursor to the end of the line.
- `Ctrl + W` - Delete the word to the left of the cursor.
- `Alt + B` - Move the cursor one word to the left.
- `Ctrl + B` - Go back one character
- `Alt + F` - Move the cursor one word to the right.
- `Ctrl + F` - Move forward one character
- `Up arrow` & `Down arrow` - provides command history
- `Tab`: Autocomplete a command or file name.
- `Ctrl + W` - cut the word before the cursor, adding it to the 
   clipboard
- `Ctrl + K`: Cut the part of the line after the cursor, adding it to 
   the clipboard.
- Ctrl + U`: Cut the part of the line before the cursor, adding it to 
   the clipboard.
- `Ctrl + Y`: Paste the last thing you cut from the clipboard. The y 
   here stands for “yank”.
- `Ctrl + L`: Clear the terminal screen.
- `Ctrl + C`: Interrupt the current process or stop a running command.
- `Ctrl + D`: Log out of the current session or exit a running shell.
- `Ctrl + Z`: Suspend the current process and move it to the 
   background. To return the process to the foreground later, use the 
   `fg process_name` command. 
- `Ctrl + S`: Stop all output to the screen. This is particularly 
   useful when running commands with a lot of long, verbose output, 
   but you don’t want to stop the command itself with `Ctrl + C`.
- `Ctrl + Q`: Resume output to the screen after stopping it with 
   `Ctrl + S`.
- `Alt + U`: Capitalize every character from the cursor to the end of 
   the current word, converting the characters to upper case.
- `Alt + L`: Uncapitalize every character from the cursor to the end 
   of the current word, converting the characters to lower case.
- `Alt + C`: Capitalize the character under the cursor. Your cursor 
   will move to the end of the current word.


Most Linux distributions remember the last 1,000 commands by default.   

#### Mice & Focus  
In a terminal, the mouse focus refers to whether the mouse cursor is active and can be used to select and paste text. Some terminal emulators allow you to turn the mouse focus on and off using a keyboard shortcut or a menu option.  
For example, in the Gnome Terminal, you can turn mouse focus on and off by pressing Ctrl + Shift + M. When mouse focus is on, you can use the mouse to select text, copy it to the clipboard, and paste it into the terminal. When mouse focus is off, the mouse cursor is inactive and you cannot use it to select or paste text.  
Double clicking on a word copies it and pressing the middle mouse button will cause the text to be pasted at the cursor location.  
`Ctrl + C` & `Ctrl + V` don't perform copy and paste in the terminal window. They have different meanings that were assigned to them before the release of Ms Windows.  
`Ctrl + C` is used to interrupt or terminate the current process, while `Ctrl + V` is used to insert a control character into the terminal.   
To copy and paste text in the terminal, you typically use keyboard shortcuts or mouse operations. For example, you can use `Ctrl + Shift + C` to copy selected text and `Ctrl + Shift + V` to paste the text from the clipboard.   

To end a terminal session, you can use one of the following methods:  
- Close the terminal window - Click the close button on the terminal window to close the session.
- Log out of the shell - Type `exit` at the command prompt and press `Enter`. This will log you out of the shell and close the terminal session.
- Terminate the shell process - Press `Ctrl + D` at the command prompt to terminate the shell process and close the terminal session.  
Even if the terminal is closed, several terminal sessons continue running behind the graphical desktop. We can access these sessions called virtual consoles by pressing `Ctrl + Alt + F1` through `Ctrl + Alt + F6` on most Linux distributions.  
When a session is accessed, it presents a login prompt into which we enter our username and password.  
To switch from one virtual console to another, press `Alt + F1` through `Alt + F6`. On most systems we can return the graphical desktop by `Alt + F7`   

### SIMPLE COMMANDS  
- `date`: Displays current date and time. 
- `cal`: Display the calendar of the current month
- `df`: Displays the amount of free space on your disk drives
- `free`: Displays the amount of free memory

### NAVIGATION  
Navigating the file system in the Linux command line can be done using the following basic commands:
- `ls` - List the contents of a directory. By default the current working directory.
- `cd` - Change the current working directory.
- `pwd` - Print the current working directory.
- `..` - Parent directory (go up one directory level).
- `.` - Current directory (stay in the same directory).
- `/` - Root directory (go to the top-level directory).
- `~` - shorthand for the home directory of the current user.  
Example usage:  
```
$ pwd
/home/user
$ ls
Documents  Pictures  Music
$ cd Documents
$ pwd
/home/user/Documents
$ cd ..
$ pwd
/home/user
$ cd /
$ pwd
/
$ cd ~
$ pwd
/home/user
```    
Like windows, a Unix-like operating system such as Linux organizes files in a hierarchical directory structure. i.e. a tree like pattern of directories which may contain files and other directories.  
The first directory is the `root` directory.  
Windows has a separate filesystem tree for each storage device whereas Unix-like operating systems have a single filesystem tree regardless of how many devices are attached to the computer.  
The storage devices are mounted(attached) at various points on the tree according to the whims of the system admin.  
At any given time we are inside a single directory, we can see the files and sub directories  contained in the directory and the pathway to the directory above us. (`parent directory`)  
The directory we are currently standing in is called the `current working directory`.  
When we first log in to our system/ start our terminal emulator session, our current working directory is set to our `home directory`.  
Each user account is given it's own home directory and its the only place a regular user is allowed to write files.   

##### Pathname  
A pathname is a string of characters that specify the location of a file or directory in a file system.  
We specify pathnames in one of two ways:  
- Absolute path name: Begins with the root directory and follows the 
  tree branch by branch until the path to the desired directory/ file 
  is completed. e.g. `/home/user/documents/file.txt`. The root is represented by the lading slash in the pathname.
- Relative pathname: specifies the location of a file or directory 
  starting with(relative to) the current working directory.  if the 
  current working directory is `/home/user/documents`, then 
  `file.txt` is a relative path name for the file 
  `/home/user/documents/file.txt`.  
In general if we don't specify a pathname to something, the working directory is assumed.  

##### Shortcuts  
- `cd` - changes the working directory to your home directory. 
- `cd -` - changes the working directory to the previous working directory.
- `cd ~ user_name` - changes the working directory to the home directory of the specified user. (user_name).  

Filenames that begin with a period character are hidden. This means that `ls` will not list them until you specify `ls -a`.  
When your account was created, several hidden files were placed in your home directory to configure things for your account. Some applications place configuration settings in your home directory as hidden files.  
Filenames and commands in Linux are case sensitive.  
Linux has no concept of a file extension like other operating systems. The contents and purpose of a file are determined by other means.
Do not embed spaces in filenames.  
Limit the punctuation characters in filenames to period, dash, and underscore.


***

### EXPLORING THE SYSTEM  
- `ls` - With it we can see directory contents and determine a variety of important file and directory attributes.  
Examples:  
   `ls` - list the contents of the current working directory.   
   `ls /usr` - we can specify the directory to list.  
   `ls ~ /usr` - we can specify multiple directories. The user's home    
   directory `~` and the `/usr` direcory.  
We can change the output format to reveal more detail.  
`ls -l` - change the output to long format.

##### Options & Arguments  
Commands are often followed by one or more options that modify their behavior and further by one or more arguments(items upon which the command acts).  
Options are also called `flags` and are usually single letters preceded by a hyphen `-` or words(long options) preceded by two dashes `--`.    
Arguments can be filenames, directories, numbers or other data.  
Syntax:   
```
command [options] [arguments]
```  
Examples:
`ls -a`, `ls --all`   
many commands allow multiple short options to be strung together  
Example: 
`ls -lt` 
`l` option produces long format  
`t` option sorts the results by files modification time  
command options are case sensitive  

| OPTION | LONG OPTION | DESCRIPTION |
|----|----|----|
|  -a  |  --all  | list all files including hidden files |
| -A | --almost-all | list all contents except current & parent directory |
| -d | --directory | used in conjunction with `l` option to see the details bout the directory rather than its contents |
| -F | --classify | Will append an indicator character to the end of each listed name e.g. `/` if the name is a directory. |
| -h | --h-readable | In long format listings, display file sizes in human readable format rather than in bytes |
| -l | | Display the results in long format |
| -r | --reverse | Display results in reverse order. Normally, ls displays results in ascending alphabetic order. |
| S | | sort results by file size |
| -t | | sort results by modification time |
| -ct | | sorts the output of the `ls` command by file creation time |  

File creation time and file modification time are different concepts in a file system.

File creation time, also known as `birth time`, is the time when a file was first created on the file system.
File modification time, also known as `mtime`, is the time when a file's content or metadata was last changed.
In general, file modification time changes more frequently than file creation time and is often used to determine the "freshness" of a file. On some file systems, file creation time is not preserved when a file is copied, moved, or backed up, making file modification time a more reliable indicator of a file's history.  

#### The Long Format  
Also known as the detailed format for the `ls` command.  
It provides additional information about each file or directory in the output. It is specified using the `-l` option.  
When using the long format, each file or directory is displayed on a separate line and the following fields are shown for each:  
- Permissions/ Access rights: Specifies the read, write, and execute permissions for the file's owner, group, and others.
- Number of links: Indicates the number of hard links to the file.
- Owner name: The username of the file's owner.
- Group name: The name of the group that owns the file.
- Size: The size of the file in bytes.
- Modification time: The date and time the file was last modified.
- File name: The name of the file or directory.

![ls -l](https://user-images.githubusercontent.com/86722164/215476631-077062fb-0fc1-4268-b3ed-8094c5e478d3.PNG)  
`-` indicates a file while `d` indicates directory in the permission field.  

#### Determining File Type  
Filenames in Linux are not required to reflect the file's contents. The `file` command is used to determine a file's type. When invoked, the command will print a brief description of the file's contents.

![ls -l](https://user-images.githubusercontent.com/86722164/215478610-2020f9ee-f160-4515-9b44-23c6eb233e4c.PNG)  

#### Viewing File Contents  
Throughout our Linux system, there are many files that contain human readable text. Text is a simple one-to-one mapping of characters to numbers. Each character translating to one byte of data.  
The reason for examining files is because many of them contain system settings called `configuration files`, are stored in text format. Being able tor read them gives insight about how the system works. Also, some of the programs that the system uses called `scripts` are stored in this format too.  
1. `cat` - It displays the contents of the file in the terminal. 
 
   ```
   cat file.txt
   ```  
2. `head` - Displays the first few lines of a file. 
 
   ```
   head -n 5 file.txt
   ```  
3. `tail` - Displays the last few lines of a file.  

   ```
   tail -n 5 file.txt
   ```  
4. `more` - Similar to `less` but is less flexible and less powerful  
   
   ```
   more file.txt
   ```  
5. `less` -  allows you to view the contents of a file one page at a time.  

   ```
   less file.txt
   ```
Less allows us to scroll up and down through a multi page file.  
To exit `less` press `q`.    
There are other commands, like `sed`, `awk`, and `grep` that can also be used for this purpose, but they are more advanced and can be used for more complex tasks.  

##### Commands Used With `Less`  
- Page down: Press the `Space` key to move one page down in the file.
- Page up: Press the `b` key to move one page up in the file.
- Line down: Press the `Down arrow key` to move one line down in the file.
- Line up: Press the `Up arrow key` to move one line up in the file.
- Search: Press the `/` key to search for a string in the file. For example:  
   ```
   /search_string
   ```  
- `n`: Search for the next occurrence of search_string
- `1G` / `g`: Move to the beginning of a text file.
- `g`: Move to the end of a text file.
- Quit: Press the `q` key to exit less.
- Help: Press the `h` key to access the help menu.  

Less falls into a class of programs called `pagers` i.e. programs that allow the easy viewing of long text documents in a page by page manner.  

### DIRECTORIES IN THE LINUX SYSTEM  
The Linux file system is organized into a hierarchical tree structure, with the root directory `(/)` at the top and various subdirectories below it. Some of the common directories in the Linux system include:  
- `/bin` - Contains binary executable files that are used by the system and users.
- `/boot` - Contains the files needed to boot the system, including the kernel, boot loader, and system configuration files.
- `/dev` - Contains device files, which represent hardware devices and system resources. Here is where the Kernel maintains a list of all devices it understands.
- `/etc` - Contains configuration files for the system and applications. e.g. the `/etc/passwd` file contains a list of user accounts.
- `/home` - Contains the home directories for individual users.
- `/lib` - Contains library files that are used by the system and applications.
- `/media` - Contains mount points for removable media, such as CDs and USB drives.
- `/mnt` - Contains mount points for file systems that are temporarily mounted.
- `/opt` - Contains optional software packages that are not part of the core system.
- `/root` - The home directory for the root user.
- `/sbin` - Contains system-level binary executable files.
- `/tmp` - Contains temporary files that are automatically deleted when the system reboots.
- `/usr` - Contains user-level files, including executables, libraries, and documentation.
- `/var` - Contains variable data files, such as logs, databases, and backups.  

### MANIPULATING FILES AND DIRECTORIES  
Since the shell uses filenames so much, it provides special characters to help us rapidly specify a group of filenames.  
These special characters are called `wild cards`.  
Using wild cards allows us to select filenames based on patterns of characters.  
Examples:  
- `*` - matches any number characters  
  `ls *.txt` - lists all files ending with .txt  
- `?` - matches a single character.  
  `file?.txt` - matches files like file1.txt  
- `[ ]` - matches a range of characters/ any one of the characters 
   enclosed within the brackets 
  `file[0-9].txt` matches files file0.txt, file1.txt, etc.
- `[! ]` - matches any character that is not in the specified range.   
  `file[!0-9].txt` matches files filea.txt, fileb.txt, etc.  
- `{ }` matches one of a set of characters separated by a comma.   
  `file{1,2,3}.txt` matches files file1.txt, file2.txt, file3.txt.  
- `[[:class:]]` - matches a character that is a member of the 
   specified class  
   the most commonly used character classes in Linux:
  - `[:alnum:]` matches any alphanumeric character(letters and 
    digits).
  - `[:alpha:]` matches any alphabetical character.
  - `[:digit:]` matches any digit.
  - `[:lower:]` matches any lowercase character.
  - `[:upper:]` matches any uppercase character.
  - `[:punct:]` matches any punctuation character.
  - `[:space:]` matches any whitespace character like space, tab and 
    newline.  

#### Creating Directories   
To create a directory in Linux, you can use the `mkdir` command. Here's the syntax:  
```
mkdir directory_name
```  
You can also create multiple directories at once by specifying multiple names separated by spaces:  

```
mkdir dir1 dir2 dir3
```  
By default, `mkdir` will only create a single directory level. To create nested directories, you can use the `-p` option, which will create all intermediate directories as needed:   
```
mkdir -p path/to/nested/directories
```  

#### Copying Files & Directories  
To copy files and directories in Linux, you can use the `cp` command. Here's the basic syntax for copying a single file:  
```
cp source_file destination_file
```  
To copy a directory and its contents, you need to use the `-r` or `--recursive` option:  
```
cp -r source_directory destination_directory
```  
Note that if the destination is an existing directory, the source directory and its contents will be copied into the destination directory as a subdirectory. If the destination is an existing file, the `cp` command will overwrite the file with the source directory, effectively replacing it with a copy of the source directory.   

##### Options Used With `cp`  
- `-a` or `--archive` - This option is equivalent to `-dpR`, and it 
  preserves the original file attributes, including the owner, 
  permissions, timestamps, and links. Normally, copies take on default 
  attributes of the user performing the copy.
- `-f` or `--force` - This option overwrites existing files and 
  suppress warnings, but it doesn't prompt for confirmation.
- `-i` or `--interactive` - This option prompts for confirmation 
  before overwriting existing files.
- `-r` or `--recursive` - This option allows you to copy directories 
  recursively, including all of their contents.
- `-v` or `--verbose` - This option provides verbose output, showing the names of files as they are copied.
- `-u` or `--update` - This option only copies files that either don't 
  exist or are newer than the existing corresponding files in the 
  destination directory.
- `-t` or `--target-directory` - This option  allows you to specify 
  the target directory where you want to copy the files.  

  ```
  cp -t target_directory source_file(s)
  ```  
  Note that when using the -t option, the target directory must be 
  specified before the source files.  
- `-s` or `--symbolic-link` - This option creates symbolic links 
  instead of copying files.  
 
  ```
  cp -s source_file symbolic_link
  ```  
  Note that symbolic links are similar to shortcuts or aliases, and 
  they point to the original file instead of creating a copy. When you 
  modify the original file, the changes will be reflected in the 
  symbolic link as well.

- `-b` or `--backup` - This option makes backup copies of existing 
  files before they are overwritten. The backup copy is named with a 
  suffix specified by the `version-control` option. By default, the 
  suffix is `~`.  
  ```
  cp -b file.txt new_file.txt
  ```  
  Note that if the file new_file.txt already exists, a backup copy 
  named new_file.txt~ will be created before the original file is 
  overwritten. The original contents of new_file.txt will be preserved 
  in the backup copy.

- `--no-clobber` - This option prevents existing files from being 
  overwritten.  If a file with the same name already exists in the 
  destination directory, the `cp` command will not overwrite it, and 
  will instead exit with an error message.  

  ```
  cp --no-clobber file.txt new_file.txt
  ```   

#### Moving & Renaming   
The `mv` command allows you to rename and move files/ directories to a different directory.   
For example, to move the file `file.txt` from the current directory to the directory `/tmp`, you would run:  

```
mv file.txt /tmp
```  
To rename the file `file.txt` to `new_file.txt`, you would run:  

```
mv file.txt new_file.txt
``` 
Note that if the destination is an existing file, it will be overwritten by the source file. If the destination is a directory, the source file will be moved into that directory.

 
to move the directory `dir1` from the current directory to the directory `/tmp`, you would run:  
```
mv dir1 /tmp
```  
To rename the directory `dir1` to `new_dir`, you would run:  
```
mv dir1 new_dir
```  
Note that if the destination is an existing directory, it will be overwritten by the source directory. If the destination is a directory, the source file will be moved into that directory.  \

#### Removing Files & Directories   
To remove files and directories in Linux, you can use the `rm` command. Here's the basic syntax for removing a file:  
```
rm file...
```  
Here's the basic syntax for removing a directory:  
```
rm -r directory...
```   

##### Options used with `rm`  
-`-f` or `--force`: Forces the removal of files and directories and 
  suppresses error messages.
- `-i` or `--interactive`: Prompts the user before removing each file 
  or directory.
- `-r` or `--recursive`: Removes the contents of directories 
  recursively.
- `-v` or `--verbose`: Prints the name of each file or directory as it 
  is removed.

Note that the `rm` command is a powerful and dangerous command, as it permanently deletes files and directories. Be careful when using it, and make sure you are deleting the correct files and directories. You can use the `-i` or `--interactive` option to prompt the user before removing each file or directory. You can optionally test with `ls` to see which files to be deleted.

### LINKS    
In Linux, there are two types of links you can create: `hard links` and `symbolic`(soft) links.  
A hard link creates a new directory entry for an existing file. This means that the file will appear in multiple locations, but it is actually the same file and any changes made to one hard link will affect all of the other hard links.  
Here's the basic syntax for creating a hard link:  
```
ln source_file hard_link
```  
A symbolic link, on the other hand, is a special file that points to another file or directory. When you access a symbolic link, the system will follow the link to the target file or directory.  
Here's the basic syntax for creating a symbolic link:  
```
ln -s target_file symbolic_link
```  
By default every file has has a single hard link that gives the file its name. When we list a directory with hard links, we will see no special indication of the link as they are indistinguishable from the files themselves. When a hard link is deleted, the link is removed but the contents of the file itself continue to exist until all links to the file are deleted.  
Symbolic links were created to overcome the limitations of hard links. They work by creating a special type of file that contains a text pointer to the referenced file or directory. If we write something to the symbolic link, the referenced file is written to. However, when we delete a symbolic link only the link is deleted. If the file is deleted before the link, the link will exist but will point to nothing. In this case the link is said to be broken. `ls` will display broken links in a color to distinguish them. A leading `l` in a file listing shows its a symbolic link.    
In summary, hard links provide a direct link to the original file, while symbolic links provide a link to a target file or directory through a special file.   

##### Hard Vs Symbolic Links    
| Hard Links | Symbolic Links |
| ---------- | -------------- |
| Creates a new directory entry for an existing file | Creates a special file that points to another file or directory. |
| The hard link and the original file are essentially the same file, and any changes made to one will affect the other| The symbolic link and the target file are not the same file, and changes made to the target file will not affect the symbolic link. |
| A hard link cannot be created for a directory. | A symbolic link can be created for a file or a directory. |
| The hard link and the original file have the same inode number (`ls -il`), which means they share the same data on the file system. | The symbolic link and the target file have different inode numbers, which means they are separate entities on the file system. |
| The hard link and the original file will have the same permissions and ownership.| The symbolic link can have different permissions and ownership than the target file | 
| Cannot reference a file outside its own file system (same disk partition) |  

### WORKING WITH COMMANDS  
#### Types of Commands    
- Built-in commands: These are commands that are built into the shell 
  and executed directly by the shell without having to launch a 
  separate executable file. Examples of built-in commands include 
  `cd`, `pwd`, `echo`, and `exit`.
- `External commands`: These are commands that are executed by 
  launching a separate executable file. Examples of external commands 
  include `ls`, `cat`, `cp`, and `rm`.
- Scripts/ Executable program: These are files that contain a series 
  of commands that can be executed as a single unit. Scripts can be 
  written in various scripting languages, such as `shell scripts`, 
 `Perl scripts`, and `Python scripts`.
- System commands: These are commands that are used to manage system 
 resources, such as process management, file system management, and 
 network management. Examples of system commands include `ps`, `kill`, 
 `mount`, and `ifconfig`.
- Application commands: These are commands that are specific to a 
  particular application, such as a text editor, a web browser, or a 
 database management system. Examples of application commands include 
 `vi`, `firefox`, and `mysql`.
- Alias - Commands that we define ourselves built from other commands.  

#### Identifying Commands    
In Linux, you can identify a command in the following ways:  
- Using the `which` command: The which command is used to locate a 
  command in the system's PATH. It works only for executable programs. 
  For example, to find the location of the ls command, you can run:  
  ```
  which ls

  #output: /usr/bin/ls
  ```  

- Using the `type` command: The type command is similar to the `which` 
  command and can be used to display information about a command, such 
  as whether it is a built-in command, an external command, or an 
  alias. For example, to display information about the ls command, you 
  can run:  
  ```
  type ls

  #output: ls is aliased to `ls -F --color=auto --show-control-chars'
  ```  
- Using the `command` command: The command command is used to run an 
  external command, bypassing any aliases or shell functions with the 
  same name. For example, to run the external `ls` command, you can 
  run:  
  ``
  command ls
  ```   

#### Command Documentation     
- Using the `man` command: The `man` (manual) command is used to 
  display the manual pages for a command. The manual pages provide 
  detailed information about the command, including its options and 
  usage. For example, to display the manual page for the `ls` command, 
  you can run:  
  ```
  man ls
  ```    

  Man page organization:  
  1. User commands 
  2. Programming interface for kernel system calls
  3. Programming interface for the C library  
  4. Special files such as device nodes and drivers.
  5. File formats  

  to refer to a specific section:  
  ```
  man 5 passwd
  ```  

- Using the `--help` option: Many commands in Linux provide a `--help` 
  option that displays a brief summary of the command's options and 
  usage. For example, to display the help information for the `ls` 
  command, you can run:  
  ```
  ls --help
  ```

- Using the `info` command: The info command provides an alternative 
 to the man command, and displays the documentation for a command in a 
 more user-friendly format. For example, to display the information 
 for the `ls` command, you can run:  
  ```
  info ls
  ```
- The `apropos` command in Linux is used to search for a keyword in 
  the manual pages of installed commands. The `apropos` command 
  searches for the keyword in the short descriptions of the manual 
  pages, and provides a list of commands that may be related to the 
  keyword.
  Here's an example of using the apropos command to search for 
  commands related to the word "copy":  
  ```
  apropos copy
  ```  

  The first field in each line of output is the name of the man page 
  and the second field is the section.   

- The `whatis` command in Linux is used to display a brief description 
  of a command. It searches the manual page database and displays the 
  first line of the manual page for a command. The `whatis` command is 
  a quick and easy way to get a general idea of what a command does, 
  without having to view the entire manual page.  
  ```
  whatis ls

  #output: ls (1) - list directory contents
  ```  
  The number in parentheses indicates the section of the manual where 
  the command's manual page can be found.

#### Alias  
- `alias`  
  An alias in Linux is a way to create a custom shortcut for a 
  command. An alias allows you to run a command using a different name 
  or with different options. Aliases are defined in the shell 
  configuration file, such as `~/.bashrc` for the bash shell, and are 
  loaded automatically each time you start a new shell session.  
  Here's an example of how to create an alias for the ls command:  
  ```
  alias ll='ls -l'
  ```  
  `ll` will now list the contents of the current directory in long 
  format.  
  To remove an alias, the `unalias` command is used  
  ```
  unalias ll
  ```  
  To see all aliases defined in the environment, use the `alias` 
  command with no arguments.  
  when we define aliases on the command line, they vanish after the 
  shell session ends.  
  If you want to make an alias permanent, you need to add it to the 
  shell configuration file, such as `~/.bashrc` for the bash shell. 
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
#### TERMINAL EMULATORS  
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

#### CURSOR MOVEMENTS

- `Left arrow` - Move the cursor one character to the left.
- `Right arrow` - Move the cursor one character to the right.
- `Ctrl + A` - Move the cursor to the beginning of the line.
- `Ctrl + E` - Move the cursor to the end of the line.
- `Ctrl + U` - Delete the text from the cursor to the beginning of the line.
- `Ctrl + K` - Delete the text from the cursor to the end of the line.
- `Ctrl + W` - Delete the word to the left of the cursor.
- `Alt + B` - Move the cursor one word to the left.
- `Alt + F` - Move the cursor one word to the right.
- `Up arrow` & `Down arrow` - provides command history  

Most Linux distributions remember the last 1,000 commands by default.   

#### MICE & FOCUS  
In a terminal, the mouse focus refers to whether the mouse cursor is active and can be used to select and paste text. Some terminal emulators allow you to turn the mouse focus on and off using a keyboard shortcut or a menu option.  
For example, in the Gnome Terminal, you can turn mouse focus on and off by pressing Ctrl + Shift + M. When mouse focus is on, you can use the mouse to select text, copy it to the clipboard, and paste it into the terminal. When mouse focus is off, the mouse cursor is inactive and you cannot use it to select or paste text.  
Double clicking on a word copies it and pressing the middle mouse button will cause the text to be pasted at the cursor location.  
`Ctrl + C` & `Ctrl + V` don't perform copy and paste in the terminal window. They have different meanings that were assigned to them before the release of Ms Windows.  
`Ctrl + C` is used to interrupt or terminate the current process, while `Ctrl + V` is used to insert a control character into the terminal.   
To copy and paste text in the terminal, you typically use keyboard shortcuts or mouse operations. For example, you can use Ctrl + Shift + C to copy selected text and Ctrl + Shift + V to paste the text from the clipboard.   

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
- `ls` - List the contents of a directory.
- `cd` - Change the current working directory.
- `pwd` - Print the current working directory.
- `..` - Parent directory (go up one directory level).
- `.` - Current directory (stay in the same directory).
- `/` - Root directory (go to the top-level directory).  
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
```



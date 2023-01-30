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


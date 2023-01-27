A process can be thought of as an instance of a program in execution.  
Each process has its own unique process ID through which it is identified in the system.  
Besides its own ID, a parent's process ID is also associated with a process.  
### THE MAIN() FUNCTION  
A C program always starts with a call to `main()` function. This is the first function that gets called when a program is run.  
The prototype of the `main()` function is:  
```
int main(int argc, char *argv[]);
```
- The return type of the `main()` function is `int`. When the `main()` function exits, the program finishes, and a return type from `main()` would signify whether the program got executed properly or not. 0 means the program got executed successfully. Any other return value indicate failure.  
- The `main()` function accepts two arguments. one is the number of command line arguments and the other is the list of all command line arguments.  
The name of the program we use to execute is also treated as a command line argument.  
Since the program is run on the terminal, the return value from `main()` is also sent to it. You can use the Bash shell special parameter `$` as shown below to check the return value.  
```
echo $?
0
```
When a c program is executed by the kernel, an `exec` function is used to trigger the program.  
A typical startup routine is called just before the `main()` function of the program.  
Similarly, when the program ends execution, then also a typical end routine is called.  
If we look at any executable file, we will find that it specifies the start routine and end routine addresses as the first routine and last routine to be called.  
The startup routine takes the command line arguments environment etc. from the kernel and passes them to the `main()` function.  
The whole process of comprising of startup and end routine is done by the linker in the linking stage of the compilation process.  

### ENVIRONMENT LIST
Type the command `env` on you linux prompt and you will gget a list of name=value pairs representing your shell environment.  
Similarly, a process also has its environment. There are two ways in which we can access a process environment:  
- Through the global variable `extern char **environ`.
- Through the third argument to the `main()` function `char *envp[]`  

Historically, a third argument( environment array) to the `main()` function was present. Even though we don't use this third argument when specifying the `main()` function, we can access it inside the program.  
The following code snippet specifies how to access the environment from within a process:  

```
#include<stdio.h>
#include<stdlib.h>
#include<unistd.h>

extern char **environ;

int main(int argc, char *argv[])
{
  int count = 0;

  printf("\n");
  while(environ[count] != NULL)
  {
    printf("[%s] :: ", environ[count]);
    count++;
  }

  char *val = getenv("USER");
  printf("\n\nCurrent value of environment variable USER is [%s]\n",val);

  if(setenv("USER","Arora",1))
  {
    printf("\n setenv() failed\n");
    return 1;
  }

  printf("\n Successfully Added a new value to existing environment variable USER\n");

  val = getenv("USER");
  printf("\nNew value of environment variable USER is [%s]\n",val);

  while(1)
  {
    sleep(2);
  }
  return 0;
}
```  

We have used the global variable `environ` to access all the environment variables. we also have used two functions:  
- `getenv`: Get value of a particular environment variable
- `setenv`: set a new value to an environment variable   

The above code prints the whole environment list to stdout andused the `getenv` to get the `USER` environment variable and `setenv` to change its value.


### HOW TO SET AND GET ENVIRONMENT VARIABLES IN C

The `for` loop is the first of he three shell looping constructs.  
The loop allows for specification of a list of values. A list of commands is executed for each value in the list.  
Syntax  
```
for variable in list; do
    commands
done
```  
The `list` can be a series of items separated by spaces, a range of numbers, or the output of a command.  
The `commands` inside the loop will be executed for each item in the list.  
The current item in the list is stored in the `variable`, which can be used within the command.  
Examples:  
1. Using a for loop to iterate over a range of numbers:
```
for i in {1..5}; do
    echo $i
done
```  
This will output the numbers 1 through 5.  

2.  iterate over the output of a command:  
```
for file in $(ls); do
    echo $file
done
```  
This will output the name of each file in the current directory.  


 

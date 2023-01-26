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

If the `list` parameter is not present in a `for` loop in Bash, the loop will iterate over the positional parameters passed to the script, or the command line arguments.  
For example, the following script will print the arguments passed to it:  
```
#!/bin/bash

for arg; do
    echo $arg
done
```
Another way to accomplish the same without `list` parameter is to use the special variable `"$@"` which represents all the command line arguments and use it in the for loop as:  
```
#!/bin/bash

for arg in "$@"; do
    echo $arg
done
```  
If you do not specify any arguments to the script, the loop will iterate zero times and no commands inside the loop will be executed.  

Example 1: Making a backup copy of each .xml file  
```
# list all .xml files in a variable
xml_files=$(ls *.xml)

# use the variable as the list for the for loop
for file in $xml_files; do
    # make a backup copy of each file
    cp "$file" "$file".bak
done
```  

Example 2: Listing text files in /sbin directory 
```
# list all files in /sbin in a variable
sbin_files=$(ls /sbin)

# use the variable as the list for the for loop
for file in $sbin_files; do
    # check if the file is a text file
    file /sbin/$file | grep ASCII
done
```  

Example 3: Converting HTML files to PHP files  
```
# list all .html files in a variable
html_files=$(ls *.html)

# use the variable as the list for the for loop
for file in $html_files; do
    # remove the .html extension and add .php
    new_name="${file%.*}.php"
    # convert the file and save it with the new name
    cat beginfile > "$new_name"
    cat "$file" | sed -e '1,25d' | tac | sed -e '1,21d'| tac >> "$new_name"
    cat endfile >> "$new_name"
done
```


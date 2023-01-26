### 1. ASSIGNMENT OPERATOR `=`  
Used for initializing or changing the value of a variable.  
No spaces are allowed after the `=`.  
Syntax  
```
variable=value
```  
For example, the following command assigns the value "Hello, world!" to the variable "greeting":  
```
greeting="Hello, world!"
```  
You can also use the assignment operator to assign the value of one variable to another:  
```
x=5
y=x
```  
In this example, the value of the variable "x" is assigned to the variable "y". After this assignment, the value of "y" is also 5.  
You can also use the assignment operator with arithmetic expressions:  
```
x=5
y=10
result= $((x + y))
```  
In this example, `result` will be assigned with 15 after this operation.

It's worth noting that in bash the spaces around the `=` sign are important. For example, `x = 5` will not assign 5 to x , but it will throw an error.  

### 2. TEST OPERATOR `[`
Also known as the test command or the `[` command.  
It is used to evaluate an expression and determine if it is true or false.  
It is typically used in conditional statements, such as if/then/else statements or while loops to control the flow of the script.  
It takes the following basic form.  
```
[ expression ]
```  
or  
```
test expression
```  
The expression can be any combination of values, variables, and operators that evaluate to either true or false.  
Some common examples of expressions that can be used with the test operator include:
- checking if a file or directory exists:
  `[ -e /path/to/file ]` or `test -e /path/to/file`  
- checking if a variable is set:  
  `[ -n "$var" ]` or `test -n "$var"`  
- checking if a sting is equal to another string:  
  `[ "$string1" = "$string2" ]` or `test "$string1" = "$string2"`  

The test operator returns an exit status of 0 if the expression is true, and 1 if the expression is false.  
This exit status can be used in a conditional statement such as if statement, to control the flow of the script.  
Spaces are required around the `=` sign when using the test operator to check string equality.  
```
#   =  as a test operator

if [ "$string1" = "$string2" ]
then
   command
fi

#  if [ "X$string1" = "X$string2" ] is safer,
#+ to prevent an error message should one of the variables be empty.
#  (The prepended "X" characters cancel out.)
```
### 3. Arithmetic operators:
- `+` for addition
- `-` for subtraction
- `*` for multiplication
- `/` for division
- `%` for modulus: returns the remainder of an integer division operation)
  ```
  bash$ expr 5 % 3
  2
  ```
- `**` for exponentiation
  ```
  let "z=5**3"    # 5 * 5 * 5
  echo "z = $z"   # z = 125
  ```
### 4. Comparison operators:

- `-eq` for equal to
- `-ne` for not equal to
- `-lt` for less than
- `-le` for less than or equal to
- `-gt` for greater than
- `-ge` for greater than or equal to  
  Example:  
  ```
  if [ $a -lt $b ] && [ $a -gt 10 ]
  then 
    echo "a is less than b and greater than 10"
  fi
  ```
You can also use test command with these operators instead of using []
Example:  
```
if test $a -lt $b -a $a -gt 10
then
  echo "a is less than b and greater than 10"
fi
```

### 5. Logical operators:

- `&&` for logical AND
- `||` for logical OR
- `!` for logical NOT


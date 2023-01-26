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


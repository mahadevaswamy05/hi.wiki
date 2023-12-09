**1 Where we have to use the variable name as a lengthy name and a shorter name.**
 
- Firstly we have to see the scope of the variables.

- Let's start with the **shorter** name scope.
 Shorter names may be suitable for local variables with a narrow scope, such as loop counters or temporary variables used in a small section of code.
Example 
```systemverilog
for (int i=0; i<10; i++) begin
$display("%0d",i);
end
```
In this example, we are using the variable name as a shorter name that is `i`. and here `i` scope is very small which means inside the for loop itslef.  

- Now we'll see the longer name
The longer name  
   

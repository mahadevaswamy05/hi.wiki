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
Generally longer name is for the global variables whose scope will be their Entire module/Class.    


**2. System Verilog Event Scheduler**

-> To avoid race conditions SV has introduced new regions like preponed, observed, reactive and postponed.

-> Preponed: it will store the values of the variables in the previous time slot.

-> Observed is primarily for assertion because in SV we can write assertions also. So, the language dedicates a separate region to execute the assertions.

-> Reactive region SV introduces a new construct like program block. Whatever we define within the program block everything will happen in this reactive region and it is highly recommended to use program block to create the test cases.

-> Reactive region is classified into 3 types, all 3 uses for TB.
1. Reactive region
2. Re_inactive region
3. Re_NBA region

-> How the design code executes in the active region similarly here also. Blocking assignments executes in Reactive and Non-Blocking assignments executes in Re_NBA as per the logic.

-> Suppose output skew is #0 we should not think it gets executed in the re_inactive region.

-> So, input skew executes in the observed region. Means in a particular time slot when it comes so that will be executed here because it as a delay of #1 unit. #1 unit for inputs skew. So, before the reactive region, when the reactive region comes, all the blocking assignments are executed in the reactive region. Since #1 delay is there so before the region it should be executed so in the observed region it will be executed. This is for sampling.

-> Actually, for the non-blocking assignment generally it will execute in the Re_NBA region only. Actually, what happens is this is the end of the region right. So, that’s why the written output skew will execute in the postpone region. But actually, it will execute in the Re_NBA region.

-> That’s how we separate testbench events from design events. Most of the design events happen in active regions.

-> Postponed region then finally $monitor, $strobe PLI calls happen in postponed region.

-> This is highly needed if we want to understand how the simulator deals with different kinds of events while running a simulation . What happens is the simulator classifies events; the simulator could be an event -driven simulator or a cycle-based simulator.
   
![image](https://github.com/user-attachments/assets/5370253f-207c-42d7-92ba-b5b31657286a)
 ---
**3.**

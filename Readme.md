execution context

-like a container in which all the codes is been executed 
-two components are there in it 
a) memory component(variable environment) - all the function and variables are stored in the key-value pairs
b) code component(Thread of execution) - code executed one at a time 

-JS is synchronous single threaded language
-can execute one code at a time in a specific order

-in memory component the variables declare with var is stored with value undefined 
                    the variables declare with let and const are allocated memory but remains uninitialized
-and function is stored with its complete code in it  

-global execution context - when the code is been executed then an execution context is been created 
-function execution context - when any function in that code is been invoked then this is created

-call stack
-same as stack lifo follows
-GEC comes at the bottom and when any execution context is created after the function is invoked and return is -written then that execution context is been poped and at the very last GEC will be popped

-Hoisting - can access the value of any variable or function even before declaring it  
            when you invoke the function you will get the value
            when you log any variable (var x) it will give undefined
            when you log the function it will print that complete function
I will be discussing the Call Stack. As we learned on Friday, this is the order in which the code resolves the functions being called. The thing to remember is first in last out, this means the most recent thing on the stack gets resolved first. When a function is put in the stack it will start to resolve this, if there in another function in that function it gets added to the stack as well. When functions are resolved they are taken off the stack and the script moves on to the next in line to resolve. “If the stack takes up more space than it had assigned to it, it results in a "stack overflow" error.” According to https://developer.mozilla.org/en-US/docs/Glossary/Call_stack. Here is an example from that same site to look over:
function greeting() {
   // [1] Some codes here
   sayHi();
   // [2] Some codes here
}
function sayHi() {
   return "Hi!";
}
// Invoke the `greeting` function
greeting();
// [3] Some codes here
So this is how the stack would go about resolving(this list is also from https://developer.mozilla.org/en-US/docs/Glossary/Call_stack:
1.	Ignore all functions, until it reaches the greeting() function invocation.
2.	Add the greeting() function to the call stack list.
Call stack list:
- greeting

3.	Execute all lines of code inside the greeting() function.
4.	Get to the sayHi() function invocation.
5.	Add the sayHi() function to the call stack list.
Call stack list:
- greeting
- sayHi

6.	Execute all lines of code inside the sayHi() function, until reaches its end.
7.	Return execution to the line that invoked sayHi() and continue executing the rest of the greeting() function.
8.	Delete the sayHi() function from our call stack list.
Call stack list:
- greeting

9.	When everything inside the greeting() function has been executed, return to its invoking line to continue executing the rest of the JS code.
10.	Delete the greeting() function from the call stack list.
Call stack list:
EMPTY
 

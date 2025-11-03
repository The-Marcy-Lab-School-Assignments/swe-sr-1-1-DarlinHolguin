# swe-sr-1-1

Welcome to your first short response assignment! If the code that you write is what gets your foot in the door for a job interview, how you communicate is what will get you the job. So, treat these assignments seriously! Write your responses as if you were planning on publishing them in a blog for the world to see (and, if you're confident, actually publish them!).

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

Imagine you are teaching a brand new programmer a brief lesson about functions and function calls. Your lesson should have the following components:

* A technical definition ("According to MDN, a function is...").
* An explanation of the concept with an analogy ("You can think of a function a ...")
* An example of the syntax for an arrow function using a JavaScript code block (triple backticks)
* An explanation of the syntax using the terms **arrow function**, **parameter**, **code block**, **return statement**, and **call/invoke**.

Below, we've provided an outline for your response but feel free to modify it as you see fit.

### Response

According to MDN, a function is declared when creating the binding of a new function assignment to a variable or constant. You can think of a function like a parent calling their child and instructing them to complete a task. In JavaScript when creating an arrow function your essentially coding instructions for a word that defines a task in order for it to be called by you(the parent) and then have the task done by your child(the system). Functions can be written and formatted in many different ways, but we're specifically focusing on terms/syntax of arrow functions, parameters, return statements, and calling/invoking your function.



```JS

// Create an arrow function called "washDishes" with parameters "inSink" and "isDirty"
const washDishes = (inSink, isDirty) => {
// Code block: instructions the function will follow after the arrow function.

// Return statement: prints this message if both inSink and isDirty are true
if (inSink == true && isDirty == true) {
return "The dishes in the sink are dirty and need to be washed, doing them now!" 
} else { 
     // Return statement prints this message if one or both conditions are false
    return "No dishes are dirty in the sink no need to wash dishes!"

   }

};
// Calling the function with true, true arguments
washDishes(true, true)// output:The dishes in the sink are dirty and need to be washed, doing them now!
```
This example code creates an arrow function called ```washDishes```. You could tell it is an arrow function because it contains ```=>``` between the parameter list and the function body. The parameters  ```(inSink, isDirty)``` essentially work as placeholders in order to make the code run; the system checks and needs these inputs before running the code inside the code block ```{}```. Inside the code block is where the instructions you will code for the parameters will go. As you see, the ```if``` statement checks if both conditions are true; if they are, the function returns the message saying the dishes in the sink are dirty and need to be washed. Otherwise, if conditions are not met, it returns the message saying no dishes need to be washed. The ```return``` statements tell the system what to send back when the function is called and conditions are either unmet or met. Calling the function ```washDishes(true, true)``` lets the system know to run the function with those parameters and produce an output based on the conditions inside the code block.
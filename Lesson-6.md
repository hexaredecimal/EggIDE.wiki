# EGG LANG
![alt](eggicon.png)
###### a simple programming solution

## Built-in functions
> In egg lang there are also functions which are not user declared. They are different from other function because they interact with the user. We have been using one of the functions without paying attention, the `print` function. The function takes a single argument and prints it to the standard output, or the console. There is also another function that gets input from the user, that is the `read` function. It takes no arguments, probably the most easiest function to call. 

>> `print`
>> `(`
>> `[arg-1]`
>> `)`


>> `read`
>> `(`
>> `)`


>> These functions can be called anywhere and anytime in the program. They can be used to debug the programs, but a dedicated debugger is planned. It's easy to use the built-in functions. Here is an example.

```
do(
     print("Enter name:"),

     //collect the name
     var(name, read()),

     //check if the name is not empty
     //or its not null
     if( !=(name,""),
       //if true print the name
       print(name),

       //else print an error
       print("Invalid name")
     )
)
```
> The `read` function creates a dialogue that accepts input from the user. The input is returned as a value from the function. Cancelling the dialogue will return a `null` value. We will talk about those later on, for no here is the results of the program above, assuming that I placed my name in the input dialogue.

```
Enter name
Vincent
======== Compiler Success =======
```

> If I pressed ok without filling in anything will cause the program to display `Invalid name`.
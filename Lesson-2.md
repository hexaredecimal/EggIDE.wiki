# EGG LANG
![alt](eggicon.png)
###### a simple programming solution

## comments

> Comments allow us to leave explanations and describe the processes behind our code. They all us to document our programs so that it is easy to collaborate and resume long forgotten projects. In egg lang comments are declared using the `//`. They are inspired by JavaScript. Example usage of comments.

```
//exection begins here

print(30) //show the constant to stdout.
```

>Multi-line comments are not yet possible but they will be added soon, as the language is constantly under repair.


## Scope

> Unlike other programming languages egg lang doesn't use curly braces (`{` and `}`), instead it uses the parentheses. To create a new scope we use the `do` function. It takes an infinite amount of arguments, as a comma separated list of statements. 
>> `do`
>> `(`
>> `[stmt-1] ,`
>> `... ,`
>> `[stmt-n]`
>> `)`

As it is a function, it returns the value of the last statement (or `[stmt-n]` ). The `do` function is mainly used for grouping multiple statements together. The `do` function calls can also be nested inside one another. Here is an example

```
do(
       var(n,30),
       print(n),
       do(
           print("Do do")
       )
)

```


###### [next:Lesson 3](https://github.com/Vincemcking12/EggIDE/wiki/Lesson-3 "Title")




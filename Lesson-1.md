# EGG LANG
![alt](eggicon.png)
###### a simple programming solution

### About
> Egg language is a function programming language, by functional I mean that almost everything in the language is a function and it returns a value. The languge was initially created as part of the JavaScript text book:
>> **Eloquent JavaScript**

>The egg programming language is an interpreted lisp dialect and it compiles on the web and on mobile. Some might think that creating another programming language is a waste of time and the truth is, it is a waste of time if the language is not different from the available programming languages, **`e.g Coffee script and JavaScript`**. The egg language is domain specific. It's domain is the mathematical field. The language is mainly intended to be used for computing mathematical equations and functions, but some might find it general purpose enough to do general work. So without further distractions let's jump into the language.

### Hello World
> Most programming languages start by showing the basic program, which simply greets the world. In egg lang the program is written as follows.
```
   print("Hello, world")
```
> Simple enough? python developers might feel at home. If you're from Java, C++ or other language don't be discouraged, after all this is the first tutorial. You will find that the syntax of the language is inspired by JavaScript **`(which is also the implementation language for the language and the IDE)`**
. Variables play an important part in any language as they act as placeholders for values that we want to use in our programs. This is how we declare variables in egg lang

### Variables
```
  do(
       var(name, "Vincent"),
       var(age, 18),
       print(name),
       print(age)
  )
```
> as expected the result will be like this:

```
Vincent
18
======== Compiler Success =======
```
> To declare a variable we use the `var` function, which returns the variable that has been created. It takes two arguments, separated by a comma, as follows:
>> `var `
>>`( `
>> `[Variable name] ,`
>>  `[Value]`
>> `)`

> C++ programmers might be curious about how to do the following: 
` x = y = z = 40;`

> Well, for starters egg lang doesn't have data-types but multiple assignment is possible. Here is proof:

```
do(
      var(x, var(y, var(z, 40))),
      print(x),
      print(y),
      print(z)
)
```
> running these lines of code will result with the following output:

```
40
40
40
======== Compiler Success =======
```



###### [next:Lesson 2](https://github.com/Vincemcking12/EggIDE/wiki/Lesson-2 "Title")
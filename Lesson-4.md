# EGG LANG
![alt](eggicon.png)
###### a simple programming solution

## Conditional statements

> A language without conditional statements is a poor language, luckily egg lang enjoys a fair amount of riches, so conditional statements are also available, but they are also functions just like everything else. They allow us to express mathematical algorithms more carefully and take care of unwanted scenarios. There is only one conditional function, the `if` function. It takes three arguments as follows.

>>` if `
>> `(`
>> ` [condition] ,`
>>` [true-block] ,`
>> ` [false-block] ,`
>> ` )`

> The condition must be a boolean constant (`true` or `false` ) or an operation using the logical operators. Here is an example.

```
do( 
     //declare a function called test
     var(test, 
       function(n,
         //check if n > 10
         // return true else false
         if(>(n,10), true,false)
        )
     ),

     //let's test our function
     print(test(20)),
     print(test(2))
)

```
> When compiled the results will be as follows.

```
true
false
======== Compiler Success =======
```

> The parameters for the `[true-block]` and the `[false-block]` can also be a list of statements wrapped in a `do` function.

```

do(
     if(>(30, *(2,20)),
       do(
         print("True block"),
         print("30 > 40")
       ),
       do(
          print("False block"),
          print("30 < 40")
       )
     )
)

```

> The compiler output will be as follows.

```
False block
30 < 40
======== Compiler Success =======

```

> You can change the condition or the value and compile again. You will see a different result.



###### [next:Lesson 5](https://github.com/Vincemcking12/EggIDE/wiki/Lesson-5 "Title")
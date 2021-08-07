# EGG LANG
![alt](eggicon.png)
###### a simple programming solution

## Loops

> Unlike other programming languages that follow the functional programming paradigm such as `Huskell`, egg lang provides loops. They are useful as they allow us to iterate over arrays and executive multiple statements. I find loops easier to use than `monads` in `Huskell`. There is only one loop function, the `while` function. The `while` function is mature enough to handle loops that can also be expressed using a `for` loop in other languages. The function takes two arguments as follows.

>> `while`
>> `(` 
>> `[condition] ,`
>> `[loop-body]`
>> `)`

>> As expected the `[condition]` must a boolean values, mainly the result of the condition **must** be equal to `true` in order for the loop to execute. Here is an example.

```
do(
     var(n,5),
   
     //loop while n < 0
     while(>(n,0), 
        do(
          print(n),
          //shadow n variable
          var(n, -(n,1))
        )
      )
)

```

> The compiler result will be as follows.

```
5
4
3
2
1
======== Compiler Success =======
```

###### [next:Lesson 6](https://github.com/Vincemcking12/EggIDE/wiki/Lesson-6 "Title")
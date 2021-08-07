# EGG LANG
![alt](eggicon.png)
###### a simple programming solution

## Functions
>  Egg lang is a functional programming language, functions play an important role in the language. Every statement returns a value, as a result the return value is always the value of the last statement to be executed. Functions are declared in a similar way as declaring variables. 

>> `function`
>>`(`
>> `[arg-1] ,`
>>`... ,`
>> `[arg-n] ,`
>> `[function-body]`
>> `)`

> To declare a function use the `function` function (no pun intended) and pass it as the value argument to a `var` function. Function takes a infinite amount of arguments, as those will be passed to the function when it's called. The last argument is the body of the function. This can be a single statement
as it will be used as the return value or a list of statement wrapped in a `do` function.

```
  do(
      var(printWrapper,
          function (n, print(n))
      ),
      
      printWrapper(200),
      printWrapper("Five thousand")
  )
```

## Mathematical operations

> In egg everything is a function. That rule also applies to operators such as `+` and `*` . Most operators accept two arguments, and they apply their operations to those arguments, then return a result. Here is a list of mathematical operators.

>> `*`
>> `( `
>>` [Left-Arg] ,`
>>` [Right-Arg] `
>>` )`

>> `+`
>> `( `
>>` [Left-Arg] ,`
>>` [Right-Arg] `
>>` )`

>> `-`
>> `( `
>>` [Left-Arg] ,`
>>` [Right-Arg] `
>>` )`

>> `/`
>> `( `
>>` [Left-Arg] ,`
>>` [Right-Arg] `
>>` )`

>> `%`
>> `( `
>>` [Left-Arg] ,`
>>` [Right-Arg] `
>>` )`

## Bitwise operators

> Bitwise operators operate on the bits of the value, than process it as a whole. Egg lang provides operators for shifting and for inverting bites, among others.
Here is a list of  itwise operators.


>> `>>`
>> `( `
>>` [Left-Arg] ,`
>>` [Right-Arg] `
>>` )`

>> `<<`
>> `( `
>>` [Left-Arg] ,`
>>` [Right-Arg] `
>>` )`

>> `&`
>> `( `
>>` [Left-Arg] ,`
>>` [Right-Arg] `
>>` )`

>> `|`
>> `( `
>>` [Left-Arg] ,`
>>` [Right-Arg] `
>>` )`



## Logical operators.

> Logical operators are also available in egg lang. They result to boolean values, `true` and `false`, and there are constants for true and false. Logical operators also take two arguments just like the mathematical operators. Here is a list of logical operators.


>> `>`
>> `( `
>>` [Left-Arg] ,`
>>` [Right-Arg] `
>>` )`

>> `<`
>> `( `
>>` [Left-Arg] ,`
>>` [Right-Arg] `
>>` )`

>> `<=`
>> `( `
>>` [Left-Arg] ,`
>>` [Right-Arg] `
>>` )`

>> `=>`
>> `( `
>>` [Left-Arg] ,`
>>` [Right-Arg] `
>>` )`

>> `!=`
>> `( `
>>` [Left-Arg] ,`
>>` [Right-Arg] `
>>` )`

>> `==`
>> `( `
>>` [Left-Arg] ,`
>>` [Right-Arg] `
>>` )`

>> `&&`
>> `( `
>>` [Left-Arg] ,`
>>` [Right-Arg] `
>>` )`

>> `||`
>> `( `
>>` [Left-Arg] ,`
>>` [Right-Arg] `
>>` )`

> We can store the result of the operators in variables and also return it for functions. The  constants for True and False are  `true` and `false`, quite shocking? Here is an example of using the operators

```
do(
      var(PJ, /(20,4)),
      var(Val, *(2,50)),
      var(test, >(Val, 20)),
      var(test2, ==(0,1)),
      var(cnt, true),
      var(bt, >>(Val,4)),
      var(bt2, <<(bt,2)),
      var(abt, &(1,0)),
      
      print(PJ),
      print(Val),
      print(test),
      print(test2),
      print(cnt),
      print(bt),
      print(bt2),
      print(abt)
)

```

The results will be as follows.

```
5
100
true
false
true
25
100
0
======== Compiler Success =======
```

###### [next:Lesson 4](https://github.com/Vincemcking12/EggIDE/wiki/Lesson-4 "Title")
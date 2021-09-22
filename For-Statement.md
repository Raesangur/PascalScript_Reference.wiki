## For loops
### Syntax
<details open>
    <summary> Detailed Syntax </summary>

- for_statement:
    > `for`(<sup><sub>(optional)</sub></sup> *for_init_statement*; *for_condition*; <sup><sub>(optional)</sub></sup> *for_iteration_expression*) *for_block*
    - or 
    > `for`(<sup><sub>(optional)</sub></sup> *for_init_statement*; *ranged_for_declaration* `in` *ranged_for_expression* ) *for_block*

<br>

- do_for_statement:
	> `do for`(<sup><sub>(optional)</sub></sup> *for_init_statement*; *for_condition*; <sup><sub>(optional)</sub></sup> *for_iteration_expression*) *for_block*

<br>

- for_init_statement:
    - <sup><sub>(1 ... n)</sub></sup> comma-separated declarations.
    - If used, must end in a `;`. If unused, `;` may be skipped.
    - Will be executed once before the beginning of the loop.
    - Variables declared in the *for_init_statement* in the same scope as variables declared in the *for_block*.

<br>

- for_condition:
    - A boolean-resulting expression.
    - In a regular or range-based `for` loop, this expression is evaluated at the beginning of every iteration of the loop, including the first one.
    - In a `do...for` loop, this expression is evaluated at the end of every iteration of the loop.

<br>

- for_iteration_expression:
    - <sup><sub>(1 ... n)</sub></sup> comma-separated expressions to be executed at the end of the *for_block*.
    - If unused, the preceding `;` may be skipped.
    
<br>

- for_block:
    > {
    > &nbsp;&nbsp;&nbsp;&nbsp;<sup><sub>(0 ... n)</sub></sup> statement
    > };
    
<br>

- ranged_for_declaration:
    - A declaration of a variable of type `typeof(*ranged_for_expression.begin())` or `typeof(*ranged_for_expression.begin())&`.
    - The variable declared in the *ranged_for_declaration* will be updated before each iteration of the loop
    
<br>

- ranged_for_expression:
    - An expression which resulting value has a `begin()` and `end()` function defined, that both return an object defining the `++operator` or the `operator++`
        ```c
        using rfe = ranged_for_expression,
        memberof<rfe>(begin()) == true &&
        memberof<rfe>(end()) == true &&
        std::returns(rfe.begin()).type == std::returns(rfe.end()).type &&
        (memberof<rfe.begin()>(++operator()) == true || memberof<rfe.begin()>(operator++())) &&
        memberof<rfe.begin()>(operator==(typeof(rfe.begin())) == true
        ``` 

</details>
<br>

### Example
```c
for(int i = 0; i < 6; i++) // Regular C-style for loop
    std::println(i);
```
```c
for(int i in [0 ... 9])     // Ranged-based for loop
{
    std::println(i);

    if(for.index == 5)
        break;
};
```
```c
int i = 6;
for(i)              // For loop with only condition filled in
    std::println(6 - i--);
``` 
```c
for(int[] array = [0 ... 9],    // Two initialized values & two iteration expressions
    int* ptr = array.begin();
    ptr < array.end(); *ptr = 0, ptr++)
{
    std::println(*ptr);

    if(for.index == 5)
        break;
};
```
```c
do for(int i = 0; i < 5; i++)
	std::println(i);
```
All output:
> 0 <br>
> 1 <br>
> 2 <br>
> 3 <br>
> 4 <br>
> 5
    
<br>

### do...for loop
A special flavor of the `for` loop is the `do...for` loop, in which the condition is evaluated at the end of the *for_block*.
    
<br>

### range-based loop
`for` statements can also be used to loop over an iterating range of values, such as an array, a string literal or any standard library containers.
The keyword `in` is used to denote the *ranged_for_declaration* from the *ranged_for_expression*.
These ranged-based `for` loops need the iterating object to have the `begin()` and `end()` methods defined, that both return an object able to iterate with the `++operator` or `operator++` and compare with the `operator==`.
These range-based `for` loops will simply expand in a regular `for` loop, where syntax (1) is equivalent to syntax (2).
```c
// Syntax (1)
for(int i in [0 ... 9])
{
    std::println(i);
};

// Syntax (2)
// ranged_for_expression was of type int[]&&;
// int[].begin() and int[].end() returns an int*
for(int[]&& __expression = [0 ... 9],
    int* __it = __expression.begin();
    __it < __expression.end();
    ++__it)    // If ++operator() is not available for iterator type, will try with operator++()
{
    int i = *it;
    // ranged-based for loop statements begin here:
    std::println(i);
};
```

<br>

### `for.index` variable
The `for.index` variable is an easy way to keep track of the loop index during ranged-based `for` loops (or any non-index-based `for` loops). 
This variable is normally uninitialized, but if used, will keep track of the current loop index.
For range-based `for` loops, the `for.index` variable will be calculated from the begin position and the loop iterator (see example (1)).
For other loops, there are two possibilities:
    - If the `for` loop contains a simple `for(someType i = someValue; i < someOtherValue; i++)`, and `memberof<someType>(operator-(typeof(someValue))) == true`, the `for.index` variable will be calculated from the used loop index `i` as long as this index is not modified during the loop execution (see example(2)).
    - If the `for` loop is more complicated, has an index that can't be easily calculated from or modifies the index during execution, the `for.index` variable will be calculated independently (see example(3)).

```c
// EXAMPLE (1)
// Syntax (1)
std::println("EXAMPLE 1 - Syntax 1");
for(int i in [0 ... 5])
{
    std::print(for.index + i);
};
// Syntax (2) <- Will be generated from Syntax (1)
std::println("EXAMPLE 1 - Syntax 2");
for(int[]&& __expression = [0 ... 5],
    int* __begin = __expression.begin(),
    int* __it = __begin;
    __it < __expression.end(); ++__it)
{
    int i = *it;
    std::print((__it - __begin) + i);       // for.index is simply substituted
};

// EXAMPLE (2)
// Syntax (1)
std::println("\nEXAMPLE 2 - Syntax 1");
for(int i = 5; i < 10; i++)
    std::print(i - for.index);

// Syntax (2) <- Will be generated from Syntax (1)
std::println("EXAMPLE 2 - Syntax 2");
for(int __begin = 5, int i = 5; i < 10; i++)
    std::print(i - (i - __begin));

// EXAMPLE (3)
// Syntax (1)
std::println("\nEXAMPLE 3 - Syntax 1");
for(int i = 0; i < 5; i++)
{
    std::print(i + for.index);
    
    if (for.index == 3)
        i = 5;
};

// Syntax (2) <- Will be generated from Syntax (1)
// for loop indexing variable and modified during execution, a standalone index will be generated
std::println("EXAMPLE 3 - Syntax 2");
for(int __index = 0, int i = 0; i < 5; __index++, i++)
{
    std::print(i + __index);

    if(__index == 3)
        i = 5;
};
```
Output:
>   EXAMPLE 1 - Syntax 1
>  0246810
>  EXAMPLE 1 - Syntax 2
>  0246810
>  
>  EXAMPLE 2 - Syntax 1
>  55555
>  EXAMPLE 2 - Syntax 2
>  55555
>  
>  EXAMPLE 3 - Syntax 1 
>  0246
>  EXAMPLE 3 - Syntax 2
>  0246

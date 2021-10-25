Functions are named objects that regroup a series of statements in a callable package.
## Syntax
<details open>
    <summary> Detailed Syntax </summary>

- <b><a name="function_statement"> function_statement: </a></b>
    > <sup><sub>(optional)</sub></sup> [*fnct_attributes*](#fnct_attributes) <br>
    > <sup><sub>(optional)</sub></sup> [*fnct_template_decl*](#fnct_template_decl) <br>
    > <sup><sub>(optional)</sub></sup> [*fnct_access_specifiers*](#fnct_access_specifiers) `function` [*fnct_name*](#fnct_name) (<sup><sub>(optional)</sub></sup> [*parameter_list*](#parameter_list)) <sup><sub>(optional)</sub></sup> -> [*fnct_return_decl*](#fnct_return_decl)<br>:
    > [*fnct_body_block*](#fnct_body_block)

- <b><a name="fnct_attributes"> fnct_attributes: </a></b>
    - See [Function Attributes](#attributes).
    - Any of:
        - `#discardable`
        - `#throws`
        - `#weak`
        - `#default`
        - `#delete`
        - `#overload`
        - `#override`
        - `#virtual`
        - `#inline`
        - `#interrupt`
        - Any other general [attribute](https://github.com/Raesangur/PascalScript_Ideas/wiki/attribute).

- <b><a name="fnct_template_decl"> fnct_template_decl: </a></b>
    - See [Templates](https://github.com/Raesangur/PascalScript_Ideas/wiki/templates).
    > `#template`<[*template_parameter_list*](#template_parameter_list)> <br>
    > <sup><sub>(optional)</sub></sup> `#valid_if`([*template_constraint*](#template_constraint) <sup><sub>(optional)</sub></sup>, [*template_constraint_message*](#template_constraint_message))

- <b><a name="fnct_access_specifier"> fnct_access_specifier: </a></b>
    - See [Access Specifiers](#access-specifiers)
    - One of:
        - `public`
        - `protected`
        - `private`

- <b><a name="fnct_name"> fnct_name: </a></b>
    - Function name declarator. If another function with the same name, [overload](#function-overloading) rules applies.


- <b><a name="parameter_list"> parameter_list: </a></b>
    - Zero or more comma-separated list of named function parameter declarators. If the function does not take parameters, this field can be empty.
    - Each function parameter can take the following syntax:
        > <sup><sub>(0 ... n)</sub></sup> [*fnct_parameter_attribute*](#fnct_parameter_attribute) type [*fnct_parameter_name*](#fnct_parameter_name) <sup><sub>(optional)</sub></sup> = [*fnct_parameter_initializer*](#fnct_parameter_initializer)

- <b><a name="fnct_return_decl"> fnct_return_decl: </a></b>
    - Zero or more comma-separated return types declarators. If the function does not return a value, this field can be empty.
    - This field, if not empty, is preceded by the `->` operator and followed by a `:`.
    > <sup><sub>(0 ... n)</sub></sup> type, (last `,` omitted)

- <b><a name="fnct_body_block"> fnct_body_block: </a></b>
    - Block of several instructions to be executed on function call.
    ```c
    {
        // Statements...
    };
    ```


- <b><a name="template_parameter_list"> template_parameter_list: </a></b>
    - One or more comma-separated list of named template parameter declarators.
    - Each template parameter can take one of the two following syntax, as either a type-specific template parameter or value-specific template parameter:
        > `type` [*template_parameter_name*](#template_parameter_name) <sup><sub>(optional)</sub></sup> = [*template_parameter_initializer*](#template_parameter_initializer)
        - OR
        > type [*template_parameter_name*](#template_parameter_name) <sup><sub>(optional)</sub></sup> = [*template_parameter_initializer*](#template_parameter_initializer)

- <b><a name="template_constraint"> template_constraint: </a></b>
    - A compile-time boolean expression, using the values and/or types from the template parameter lists. 
    - If the boolean expression resolves to `false`, an error is produced and the [*template_constraint_message*](#template_constraint_message) is displayed if provided.

- <b><a name="template_constraint_message"> template_constraint_message: </a></b>
    - A compile-time string literal to be displayed to the programmer if the [*template_constraint*](#template_constraint) expression was to resolve to `false`.

- <b><a name="fnct_parameter_attribute"> fnct_parameter_attribute: </a></b>
    - Any variable [attribute](https://github.com/Raesangur/PascalScript_Ideas/wiki/attribute).

- <b><a name="fnct_parameter_name"> fnct_parameter_name:
    - Variable name declarator.

- <b><a name="fnct_parameter_initializer"> fnct_parameter_initializer: </a></b>
    - A default value to be assigned to [*fnct_parameter_name*](#fnct_parameter_name) if none is provided.
    - See [Default parameter initializers](#default-parameter-initializers)
    - Valid if the value is of the same type as the parameter
    ```c
    typeof(fnct_parameter_name) == typeof(fnct_parameter_initializer)
    ```

- <b><a name="template_parameter_name"> template_parameter_name: </a></b>
    - Variable name declarator

- <b><a name="template_parameter_initializer"> template_parameter_initializer: </a></b>
    - A default value or type to be assigned to [*template_parameter_name*](#template_parameter_name) if none is provided.
    - If the associated [*template_parameter_name*](#template_parameter_name) is a type-specific template, needs to be a type.
    ```c
    std::is_type(template_parameter_initializer) == true
    ```
    - If the associated [*template_parameter_name*](#template_parameter_name) is a value-specific template, needs to be of the same type as [*template_parameter_name*](#template_parameter_name).
    ```c
    typeof(template_parameter_name) == typeof(template_parameter_initializer)
    ```


</details>
<br>

### Examples
<b><a name="example-1"> Example 1 </a></b>
```c
public function addition(int a, int b) -> int c:
    return(a + b);
```
<b><a name="example-2"> Example 2 </a></b>
```c
#overload    // warns if this function is not overloading another function with the same name
public function addition(int... manyParameters) -> int:
{
    std::println(manyParameters.count);
    std::println("Starts with: " + manyParameters[0]);
    std::println("Ends with: " + manyParameters[-1]);

    int sum = 0;
    for(int val in manyParameters):
    {
        sum += val;
    };
    return(sum);
};
```
<b><a name="example-3"> Example 3 </a></b>
```c
#template<type T, T c = 0>
#valid_if(memberof<T>(operator+(T)) == true &&
           std::returns(T.operator+(T)).type == T, "Addition must be able to be performed on specified type " + nameof(T))
public function addition(T a, T b) -> T:
    return(a + b + c);
```
<b><a name="example-4"> Example 4 </a></b>
```c
// a protected function is visible in the same module and all submodules
protected function division_with_remainder(int numerator, int denominator) -> int, int:
{
    // Division by 0 is defined behavior, returns typeof(numerator).max
    // Modulo by 0 is defined behavior, returns 0
    int result = numerator / denominator;
    int remainder = numerator % denominator;

    return(result, remainder);
};
```
<b><a name="example-5"> Example 5 </a></b>
```c
// discardable attribute allows the return value to be discarded without warnings.
// unused attribute allows the unusedValue variable to be unused without warnings.
private function print_int(int valueToPrint, #unused int unusedValue = 0) -> #discardable int l:
{
    std::string value = valueToPrint.to_string();
    std::println(value);
    return(value.length());
};

public function foo():
{
    // Call the `print_int` function will all parameters
    print_int(1, 0);

    // Call the `print_int` function with only the non-default parameter
    print_int(2);

    // Call the `print_int` function by specifying parameter access
    print_int(valueToPrint: 2);
};
```
<b><a name="example-6"> Example 6 </a></b>
```c
#weak           // The #weak attribute allows this function's behavior to be replaced at compile-time by another function with the same signature.
public function print_message(): // A function taking no arguments and returning nothing has a signature consisting of a single name and empty parentheses.
    std::println("Good morning");
    // A function consisting of a single line, like any code block, can be written without the opening { and the closing };
```
<b><a name="example-7"> Example 7 </a></b>
```c
// A function with no access specifier will default to `protected`.
#template<type IntType>
#valid_if(std::is_integer(IntType))
function outer_function(IntType valueA = IntType.max, IntType valueB):
{
    // Embedded function
    #template<type AnotherIntType>
    #valid_if(AnotherIntType == IntType)
    public function inner_function(AnotherIntType valueA = 0, IntType valueB = 0) -> AnotherIntType:
    // inner_function's valueA and valueB shadow outer_function's variables
    {
        return(valueA + valueB);
    };

    // inner_function being public means it is accessible via outer_function<T>::inner_function

    IntType myVal1 = inner_function<IntType>(valueB: valueA);            // No need to specify inner function's valueA as it has a default value

    #unused IntType myVal2 = inner_function<IntType>(myVal1, valueB);    // Regular C++-like function call

    #unused IntType myVal3 = inner_function<IntType>();                  // Using inner function's default parameters

    #unused IntType myVal4 = inner_function<>();                             // Automatic template parameter deduction (see Note 1)

    /* IntType myVal5 = inner_function<>(valueB: myVal1, valueA: myVal2); */ // ERROR: name-specified parameters must be in order.
};
```

Note 1 (see [Example 7](#example-7)): Automatic template deduction will try `int` type first, as value `0` is an int literal. If `IntType` is `int`, this will succeed. If `IntType` is not `int`, conversion will have to happen, as the `#valid_if` attribute requires `AnotherIntType` to be the same as `IntType`, and `0` is deduced to be `int`. It will then attempt to convert the `0` `int` into `IntType` to put it into `AnotherIntType`, the same way `long i = 0;` would convert `0` into a `long` before putting it into `i`. As long as `0` can be converted into the destination type `IntType`, automatic template deduction will succeed. 

<br>

## Attributes
[Attributes](https://github.com/Raesangur/PascalScript_Ideas/wiki/attribute) can be added to the front of a function, preceded by a `#` operator, to add extra information to the function, either for compilation optimization, for warning supression (or to add warnings), or to add some features to the function.
The following attributes are available for functions:
- <a name="discardable"><b> `#discardable`: </b></a>
    - The `#discardable` attribute is applied specifically to the return parameters, either as a whole or for each parameter individually. This attribute suppresses warnings if the return values are not captured during the function call.

    <a name="example-8"> Example 8: </a>
    ```c
        function foo() -> #discardable int:
            return(1);

        function bar() -> #discardable (int, int):
            return(2, 3);

        function baz() -> int, #discardable int:
        {
            return(4, 5);
        };
    ```

- <a name="weak"><b> `#weak`: </b></a>
    - When the `weak` attribute is applied to a function, this means that a function of similar signature can completely overrite the `weak` function. The `weak` function then acts as a *default* implementation of the function, that can be overritten if desired.
    - An example of this are all the functions and classes of the Standard PascalScript Library, that are all marked `weak` to allow for default functionalities to be customized.

    <a name="example-9"> Example 9: </a>
    ```c
    #weak
    public function foo():
        println("Default foo");

    #weak
    public function foo(int a):
        printlb("Default foo with parameter");

    public function foo():
        println("Good morning");

    //Error, name conflict between overloaded function foo (with good morning) and foo (with good evening)
    /* public function foo():
        printlb("Good evening");
    */

    public function bar():
    {
        foo();
        foo(0);
    };
    ```
    Output:
    > Good morning
    > Default foo with parameters

- <a name="default"><b> `#default`: </b></a>
    - In classes, some [methods have default implementations](#default-methods), that can be specified using the `default` attribute. Using the `default` attribute before a function signature means that no [*fnct_body_block*](#fnct_body_block) is given, and that the default behavior is instead desired. This is only a tool for verbosity.

    <a name="example-10"> Example 10: </a>
    ```c
    // These two classes will behave the same
    public class Foo:
    {
        int a = 0;

        #default
        constructor();

        #default
        operator==();
    };
    public class Bar:
    {
        int a = 0;
    };
    ```
    ```c
    public class Baz:
    {
        int a = 0;

        // Error: a default method cannot have a body
        /* #default
        constructor():
        {
            a = 1;
        }; */
    };
    ```

- <a name="delete"><b> `#delete`: </b></a>
    - Similar to [#default](#default), the `delete` attributes applies to methods with a default implementation. The `delete` attribute tells the compiler not to have any implementation of the specific method.

    <a name="example-11"> Example 11: </a>
    ```c
    public class Foo:
    {
        int a = 0;

        #delete constructor();

        constructor(int val):
            a = val;
    };
    ```

- <a name="overload"><b> `#overload`: </b></a>

- <a name="override"><b> `#override`: </b></a>

- <a name="virtual"><b> `#virtual`: </b></a>

- <a name="inline"><b> `#inline(level)`: </b></a>
    - The `#inline` attribute is a compiler hint to increase the likelyhood of the compiler completely inlining a function.
    - The `#inline(force)` attribute forces the compiler to inline the function, unless it is not possible to do so. This is not an inline guarantee.
    - The `#inline(never)` attribute prevents the compiler from inlining the function. This guarantees the function never gets inlined.

- <a name="interrupt"><b> `#interrupt`: </b></a>
    - The `#interrupt` attribute is used for interrupt functions that may be called from outside of the program execution flow and interrupt it.
    - The compiler will generate function entry and exit to preserve the current state of the program at the entry and exit of the specified function.
    - The compiler will check globals accessed in the function to make sure these are not wrongfully optimized (removing the need of the `volatile` keyword).


## Access Specifiers
Access Specifiers are used for inclusion in [modules](https://github.com/Raesangur/PascalScript_Reference/wiki/modules). The different function access specifiers allow for a specific function to be visible in all files including the module, in all submodules or only within a specific module. If no access specifiers are specified for a function, the `protected` access specifier is implied. 
The different functions access specifiers are:
    - `public`: The function is visible to all modules including the specific module.
    - `protected`: The function is only visible in the same module and its submodules.
    - `private`: The function is only visible in the same module.

## Function Overloading
Function overloading allows two function with different input or output parameters to share the same name. The function which signature matches the call will be resolved and called.
The `#overload` attribute on two functions sharing the same name is a warning tool that checks if there exists another function with a identical name (but different input / output parameters), and emits a warning if there is no function to overload.

<a name="example-12"><b> Example 12: </b></a>
```c
#overload
function foo():                 // FOO 1
    return;

#overload
function foo(int):              // FOO 2
    return;

#overload
function foo() -> int:          // FOO 3
    return;

// This will emit a warning as there are no other functions with the name `fo`
#overload
function fo(int) -> int:        // FO 1
    return;

// Without the #overload attribute, a warning is never emitted
function foo(int) -> int:       // FOO 4
    return;

function fo():                  // FO 2
    return;

function foo(std::string):      // FOO 5
    return;

function foo() -> std::string:  // FOO 6
    return;

function main():
{
    foo();                  // Calls FOO 1
    foo(0);                 // Calls FOO 2
    int a = foo();          // Calls FOO 3
    std::string b = foo();  // Calls FOO 6
};
```

## Default parameter initializers
Default parameter initializers can be added to any function parameters to give them a default value that will be inserted into them if a value is not provided instead.

<a name="example-13"><b> Example 13: </b></a>
```c
function foo(int a = 2, int b = 0) -> int:
    return a + b;

function bar(int a = 0, int b) -> int:
    return a + b;


function main():
{
    std::println(foo());    // Prints 2
    std::println(bar(b: 3));// Prints 3
    std::println(foo(1, 2));// Prints 3
    std::println(foo(0));   // Prints 0
};
```

## Name-specified parameters
In order to make code more verbose, or to skip some default parameters, parameter names can instead be used to target which parameter is accessed when passing arguments to a function.
The parameter names needs to be inputted in order, for compilation and optimization reasons.

<a name="example-14"><b> Example 14: </b></a>
```c
function addition(int a = 0, int b = 0) -> #discardable int:
    return a + b;

function foo():
{
    // Normal function call
    addition(1, 1);

    // Function call with all parameters name-specified
    addition(a: 1, b: 1);

    // Function call with parameter `b` name-specified, and parameter `a` not name-specified
    addition(1, b: 1);

    // Function call where the default values for `a` and `b` are used.
    addition();

    // Function call where the default value for `a` is used and `b` is given a value
    addition(b: 1);

    // Error: The parameter names need to match the order of the parameters in the function signature
    /* addition(b: 1, a: 1); */
};
```

## TODO: Name-specified return values

<b><a name="example-15"> Example 15 </a></b>
```c
function return_two_values() -> int a, #discardable int b:
    return(1, 0);

function foo():
{
    // Capture the two return values
    int a1, int b1 = return_two_values();

    // Capture the two return values by name
    int a2: a, int b2: b = return_two_values();

    // Only capture the first value.
    // This does not emit a warning as `b` is #discardable
    int a3 = return_two_values();

    // Only capture the 2nd value.
    // This does not emit a warning as the return value is captured by name
    int b3 : b = return_two_values();

    // This emits a warning as `a` is not discardable
    return_two_values();

    int a4, b4;
    a4: a, b4 = return_two_values();

    if (return_two_values(): a == 1):
        std::println("Individual values can be accessed after function call");
};
```

<a name="example-16"><b> Example 16: </b></a>
```c
function division_with_remainder(int den, int num) -> int result, int remainder:
{
  int res = den / num;
  int rem = den % num;
  return(res, rem);
}


function main():
{
  int res1: result = division_with_remainder(10, 3);

  int rem1: remainder = division_with_remainder(10, 3);

  int res2, int rem2 = division_with_remainder(10, 3);
};
```

## TODO: Variadic functions
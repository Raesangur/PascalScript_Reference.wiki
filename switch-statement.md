## Syntax

<details open>
    <summary> Detailed Syntax </summary>

- <a name="switch_statement"><b> switch_statement: </a></b>
    > `switch`([*switchee*](#switchee); <sup><sub>(optional)</sub></sup> [*switch_epsilon*](#switch_epsilon) <sup><sub>(or)</sub></sup> [*switch_hash_function*](#switch_hash_function)): [*switch_block*](#switch_block)

<br>

- <a name="switchee"><b> switchee: </a></b>
    - Expression resulting in a numerical value, an enumerated value, a floating-point, hashable value or a runtime type (as a pointer type or reference type).

<br>

- <a name="switch_epsilon"><b> switch_epsilon: </a></b>
    - valid if `typeof(switch_epsilon) == typeof(switchee)`
    - If unused, the preceding `;` may be skipped.
    - Used only if [*switchee*](#switchee) is a floating-point-resulting expression
        ```c
        std::is_floating_point(typeof(switchee)) == true
        ```

<br>

- <a name="switch_hash_function"><b> switch_hash_function: </a></b>
    - If unused, the preceding `;` may be skipped.
    - valid if [*switch_hash_function*](#switch_hash_function) is a `constexpr` function taking [*switchee*](#switchee) as a single parameter and returning an integer
        ```c
        define shf = switch_hash_function,
        std::is_function(shf) == true &&
        std::is_constexpr(shf) == true &&
        std::parameters(shf).count == 1 &&
        std::parameters(shf)[0].type == typeof(switchee) &&
        std::is_integral(std::returns(shf).type) == true
        ```
    
<br>

- <a name="switch_block"><b> switch_block: </a></b>
    > {
    > &nbsp;&nbsp;&nbsp;&nbsp; <sup><sub>(1 ... n)</sub></sup> [*case_statement*](#case_statement) <sup><sub>(or)</sub></sup> [*case_type_statement*](#case_type_statement)
    > };

<br>

- <a name="case_statement"><b> case_statement: </a></b>
    > <sup><sub>(optional)</sub></sup> [*case_attribute*](#case_attribute) `case`([*case_value*](#case_value)): [*case_block*](#case_block) 
    
<br>

- <a name="case_value"><b> case_value: </a></b>
    - one of
        - `default`
        - `error`
        - expression of type `typeof(switchee)`. 
    
<br>

- <a name="case_type_statement"><b> case_type_statement: </a></b>
    > <sup><sub>(optional)</sub></sup> [*case_attribute*](#case_attribute) `case`(`instanceof`([*case_type_value*](#case_type_value))): [*case_block*](#case_block)
        
<br>

- <a name="case_type_value"><b> case_type_value: </a></b>
    - valid if [*switchee*](#switchee) is a pointer or reference of a type that inherits [*case_type_value*](#case_type_value) 
        ```c
        typeof(switchee) inherits case_type_value == true &&
        (std::is_pointer(typeof(switchee)) || std::is_reference(typeof(switchee)))
        ```

<br>

- <a name="case_attribute"><b> case_attribute: </a></b>
    - one of
        - [`#likely`](#likely-unlikely)
        - [`#unlikely`](#likely-unlikely)

<br>

- <a name="case_block"><b> case_block: </a></b>
    > {
    > &nbsp;&nbsp;&nbsp;&nbsp;<sup><sub>(0 ... n)</sub></sup> statement
    > };
</details>

<br>

### Example:
```c
switch(uint var = 0):
{
    case(0):
    {
        std::println("Value was 0");
        continue;
    };
    case(1):
        std::println("Value below 2");
    
    #likely
    case(2 ... 9):
        std::println("Range-case value");
    case(default):
        std::println("Default value");
};
```
Output:
> Value was 0 <br>
> Value below 2

<br>

## `case(error)`
Error cases work with switch cases switching on an enumerated value, floating-point values, or with hashes.
In the previous example, if `case(error)` was added, a warning would be produced, because there cannot be errors with the parsing of integer-based switch cases.
If no error cases are provided, the default case would be used in case of an error.
If neither error of default cases are provided, the switch case would be bypassed in case of an error.
Runtime exceptions thrown from different cases do not trigger the error cases. These cases are strictly for parsing errors.
The error case is hit in the following conditions:
- for a floating-point value:
    - any NaN value
    - infinity
    -  -infinity
- for an enum:
    - value not in enum range
- for a hashable
    - exception thrown during hashing

<br>

## Ranges
With integer-based switch cases, allow for ranges of cases to be used with the `...` operator.

<br>

## Fallthrough
Cases do not fall through by default. To jump from another case to the next, the `continue` keyword can be used to jump to the next case in order. 
This continue can be located within a subbranch of the case. 

<br>

## Likely Unlikely
The `#likely` and `#unlikely` attributes allow for smart compiler optimizations, telling the compiler which switch case branch is the most or least likely to occur, so that the compiler can place it accordingly in the execution chain. Optimization behavior is not guaranteed.

<br>

## Floating-point support
Switch cases can switch on floating-point numbers. An ε must then be provided as 2nd argument to the `switch` keyword. (Otherwise, `typeof(switchee).epsilon` is used as default value).

```c
float var = 3.141592;
switch(var)     // ε omited, float.epsilon used.
{
    case(std::sqrt(2)):
        std::println("irrational √2");
    case(std::phi):
        std::println("irrational golden number");
    case(std::e):
        std::println("irrational e");
    case(std::pi):
        std::println("irrational π");
    case(default):
        std::println("Not in supported irrational list");
    case(error):
        std::println("Error while parsing number");
};
```
In this example, the default case would be used, since the epsilon value is incredibly small. 
A proper epsilon value could be provided by switching the 2nd line for `switch(var; 0.0001)`. 
If the switch was executed with such an ε, the proper π case would be selected and executed.
If the 1st line was `float var = float.NaN;`, `float var = float.infinity;` or `float var = -float.infinity;`, the error case would be selected and executed.

<br>

## Hashing
Beside integers, enums and floating-point values, it is also possible to switch on other hashable values, such a strings or arrays.
A hash function must then be provided as 2nd argument to the `switch` keyword. (Otherwise `std::hash` is used).
```c
std::string var = "Good morning";
switch(var /*; std::hash */)    // std::hash used by default
{
    case("Hello World"):                // Conversion from const char* to std::string
        std::print("Message was Hello World");
    case(std::wstring("Good morning")): // Conversion from std::wstring to std::string
        std::print("Message was good morning");
    case(1):                            // Conversion from integer 1 to string "1"
        std::print("Message was 1");    
    case(null):                         // Uses std::hash(null)
        std::print("No message");

    /* case(std::file{"dest.txt"}): */  // Compile-time error, impossible to convert a std::file into a std::string at compile-time.
    /* case("Good morning"): */         // Compile-time error, identical hash in two cases
    case(default):                      // Covers the error case
        std::print("No message or error parsing message");
};
```

<br>

## Runtime type checking
Besides values, switch statements can also be used to switch between types at runtime, specifically polymorphic instances through pointer or reference types.
In the following example, class `Vehicle` is defined and classes `Truck`, `Bicycle` and `Boat` are created to inherit from class `Vehicle`.
Type checking cases and value checking cases cannot be mixed in the same switch statement. 
```c
Vehicle* myTruck = new Truck();
switch(myTruck)
{
    case(instanceof(Bicycle)):
        continue;
    case(instanceof(Truck)):
        std::println("Land vehicle");
    case(instanceof(Boat)):
        std::println("Sea vehicle");
};
```
Output:
> Land vehicle

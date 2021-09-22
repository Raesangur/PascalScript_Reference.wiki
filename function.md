Functions are named objects that regroup a series of statements in a callable package.

### Examples
```c
int addition(int a, int b)
{
    return(a + b);
};
```
```c
int addition(int... manyParameters)
{
    std::println(manyParameters.count);
    std::println("Starts with: " + manyParameters[0]);

    int sum = 0;
    for(int val in manyParameters)
    {
        sum += val;
    };
    return(sum);
};
```
```c
#template<type T>
#valid_if (memberof<T>(operator+(T)) == true &&
           std::returns(T.operator+(T)).type == T)
T addition(T a, T b)
{
    return (a + b);
}
```
```c
int, int division_with_remainder(int numerator, int denominator)
{
    // Division by 0 is defined behavior, returns typeof(numerator).max
    // Modulo by 0 is defined behavior, returns 0
    int result = numerator / denominator;
    int remainder = numerator % denominator;

    return(result, remainder);
};
```
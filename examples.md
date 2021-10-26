This page presents a few simple algorithms in PascalScript as a reference.

## Hello World
### Basic Hello World
```c
include io: println;

function main():
    std::println("Hello World");
```

### Hello World with User Input
```c
include io: println, readln;
include string;

function main():
{
    // Capture user input until a newline is entered
    std::string name = readln();

    // Append the inputted string to "Hello " and prints the resulting string.
    std::println("Hello " + name);
};
```

## Reading from a file and writing into another file
```c
include io: file;
include string;

function main():
{
    // Some basic file names
    const std::string srcFilename  = "source.txt";
    const std::string destFilename = "destination.txt";

    // Open the source file in read mode and create a destination file.
    // If the destination file already exist, overwrite it.
    std::file srcFile  = std::file.open_read(srcFilename);
    std::file destFile = std::file.create(destFilename);

    // Read all content from the file and store it in a string
    std::string fileContent = srcFile.read_all();

    // Write all content in the newly created file
    destFile.write(fileContent);

    // Both file close automatically in the destructor.
    // They can alternatively be closed with the `std::file::close` method.
};
```

## FizzBuzz
```c
include io: println;

function main():
{
    // For the first 50 digits of FizzBuzz
    for(int i in [1 ... 50]):
    {
        // If the index is both a multiple of 3 and a multiple of 5
        if(i % 3 == 0 && i % 5 == 0):
            std::println("FizzBuzz");
        // If the index is a multiple of 3
        else if(i %% 3 == 0):
            std::println("Fizz");
        // If the index is a multiple of 5
        else if(i %% 5 == 0):
            std::println("Buzz");
        // Otherwise simply print the current index
        else:
            std::println(i);
    };
};
```

## Fibonacci Sequence
```c
include io: println;

function main():
{
    // For the first 25 fibonacci numbers
    const uint target = 25;
    uint a, b = 1;

    // Starts at 3 because both inputs are already initialized at 1
    loop(uint n = 3; n <= target; n++):
    {
        // Calculate the sum of the two inputs and store it into a temporary variable
        uint fib = a + b;
        std::println("Fibonacci(" + n + ") = " + fib);

        // Swap the inputs for the new outputs
        a = b;
        b = fib;
    };
};
```

## Dot product of two arrays
### With a regular iterating loop
```c
function main() -> int:
{
     // Two same-length input arrays
     const int[] array1 = [-5, 3, 1];
     const int[] array2 = [-1, -2, -4];

    int sum = 0;

    // Check if the arrays are of the same length
    if(array1.length != array2.length):
        return 0;

    // Multiply each of the corresponding elements together
    for(int i = 0; i < array1.length; i++):
        sum += array1[i] * array2[i];

    return sum;
}
```

### With a zipping function
```c
include algorithms: for_each;

function main() -> int:
{
    // Two same-length input arrays
    const int[] array1 = [-5, 3, 1];
    const int[] array2 = [-1, -2, -4];

    int sum = 0;

    // Check if the arrays are of the same length
    if(array1.length != array2.length):
        return 0;

    // Multiply each of the corresponding elements together using a lambda function
    std::for_each(array1, array2,
                  function (int a, int b):
                      sum += a * b;);

    return sum;

    // The lambda function automatically captures `sum` by reference.
};
```

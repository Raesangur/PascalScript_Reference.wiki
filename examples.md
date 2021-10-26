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
    std::string name = readln();
    std::println("Hello " + name);
};
```

## Reading from a file and writing into another file
```c
include io: file;
include string;

function main():
{
    const std::string srcFilename  = "source.txt";
    const std::string destFilename = "destination.txt";

    std::file srcFile  = std::file.open_read(srcFilename);
    std::file destFile = std::file.create(destFilename);

    std::string fileContent = srcFile.read_all();

    destFile.write(fileContent);
};
```

## FizzBuzz
```c
include io: println;

function main():
{
    for(int i in [1 ... 50]):
    {
        if(i % 3 == 0 && i % 5 == 0):
            std::println("FizzBuzz");
        else if(i %% 3 == 0):
            std::println("Fizz");
        else if(i %% 5 == 0):
            std::println("Buzz");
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
    const uint target = 48;
    uint a, b = 1;

    loop(uint n = 3; n <= target; n++):
    {
        uint fib = a + b;
        std::println("Fibonacci(" + n + ") = " + fib);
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
     const int[] array1 = [-5, 3, 1];
     const int[] array2 = [-1, -2, -4];

    int sum = 0;

    if(array1.length != array2.length):
        return 0;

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
    const int[] array1 = [-5, 3, 1];
    const int[] array2 = [-1, -2, -4];

    int sum = 0;

    if(array1.length != array2.length):
        return 0;

    std::for_each(array1, array2,
                  function (int a, int b):
                      sum += a * b;);

    return sum;
};
```

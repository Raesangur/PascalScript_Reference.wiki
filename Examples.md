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
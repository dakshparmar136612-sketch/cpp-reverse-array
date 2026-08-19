# C++ Reverse Array

A simple C++ program that reverses an array using a function and the two-pointer technique.

## Output

```text
7 6 5 4 3 2 1
```

## How It Works

The program uses two pointers:

- `start` points to the first element.
- `end` points to the last element.
- The elements at `start` and `end` are swapped.
- `start` moves forward and `end` moves backward.
- The process continues until both pointers meet.

## Concepts Used

- Arrays
- Functions
- Pointers/indices
- `while` loop
- `swap()`
- Array traversal

## Requirements

- C++ compiler
- C++11 or later

## How to Run

Compile the program:

```bash
g++ reverse_array.cpp -o reverse_array
```

Run the program:

```bash
./reverse_array
```

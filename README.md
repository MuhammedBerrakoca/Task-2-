# Task 2 - Finding Divisors

This is my solution for Task 2 assignment. The program finds all divisors of a given number.

## How it works

The program asks the user to enter an integer number, then it calculates and displays all divisors of that number.

### Function explanation

The `findDivisors` function works by checking each number from 1 to the input number. If the input number is divisible by the current number (remainder is zero), then that number is added to the list of divisors. This approach ensures we find all possible divisors of the number.

## How to compile and run

```
g++ findDivisors.cpp -o findDivisors
./findDivisors
```

Then follow the prompts to enter a number.

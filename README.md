# Float CLI Calculator

A simple command-line calculator for basic arithmetic operations with floating-point numbers.

## Features

- Supports basic operations: +, -, *, /, ^ (power)
- Calculates square roots (using space as operator before the number)
- Handles floating-point numbers
- Clean output formatting

## Usage

Run the program and enter your calculation in the format:

```
[number1] [operator] [number2]
```

### Examples:

- Addition: `5.5 + 2.2`
- Multiplication: `3 * 4.5`
- Division: `10 / 3`
- Power: `2 ^ 8`
- Square root: ` 25` (note the space before the number)

## Output

The program will display the calculation and result with precision formatting:

```
5.5*2.2 =  12.1
```

## Error Handling

If an invalid operator is entered, the program will output:

```
Fail.
```

## Limitations

- Currently doesn't handle division by zero gracefully
- Single operation per run (program exits after calculation)
- Basic error messaging

## What is a Variable?

A variable is data that exists somewhere in memory. You access its data by looking at the address of that memory and either reading it, or modifying it.

So what does this look like?

```cpp
// Initializes a variable of type "int" but does not hold any value, therefore x is a null (or empty) value.
// However, this initialization does reserve some space in memory to hold data in the future. In this case, 4 bytes.
int x;

// using the "=" operator, we can change the value to another value of type int, in this case "3".
x = 3;
```
*Note: Every line ends in a semicolon*

## Types of variables

All variables are eventually represented as 1s and 0s (in bytes), but different types of variables allow programmers to more easily work with different types of data.

The most familiar might be int, which is just short for integer (a signed(+/-) natural number). Here are some common ones you'll need:

| Name | Description | Size (Bytes) |
| :---: | :---: | :---: |
| int | A non-decimal number that can be negative (aka signed). | 2 |
| float | A signed number that can be a decimal (aka floating). | 4 |
| double | A signed floating number that's double the size of a float | 8 |
| void | An empty data type, normally used for functions that don't return. | 0 |
| bool  | A value type that can represent a 0 or a 1, aka true or false| 1 |
| char  | A single ASCII character, used in an array to make words | 1 |

## Operators

### Math
There are 5 arithmetic operators, these generally operate on number types like floats, doubles, and ints.
| Symbol | Function | Example |
| :---: | :---: | :---: |
| + | Adds two values | ```cpp int x = 3 + 4; // x is 7 ``` |
| - | Subtracts one value from another | ```cpp int x = 5 - 2; // x is 3 ``` |
| / | Divides one value from another | ```cpp float x = 5 / 2; // division returns a float, x is 2.5 ``` |
| * | Multiplies 2 values | ```cpp int x = 5 * 2; // x is 10 ``` |
| % | Modulo: gets remainder of division | ```cpp int x = 4 % 2; // only non-floating types, x is 0 ``` |

Use of an arithmetic operator represents an expression, meaning it returns a value. i.e. the expression ```3 + 4``` is the same as```7```. Therefore, we can say that ```x = (3 + 4);``` and ```x = 7;``` are equivalent.

*Note: we used parenthesis () to encapsulate the expression you can use parenthesis like you would in a calculator to organize an expression.*

### Boolean
there are 

### Comparison


### Assignment
# Syntax

## Types

microML has a number of basic data types. These are

+ Number :: this represents either an integer or a double
+ Char :: a character literal, written as 'c' (single quotation marks)
+ String :: a string literal, written as "hello" (double quotation marks)
+ Boolean :: true and false (written all lower case)

## Declarations

All declaration must begin with a let

```ml
let x = 5
let fact n = if (zero? n) then 1 else (n * (fact (n-1)))
```

Similar to Scheme, there are a number (a small number) of boolean tests in the standard library ending with ?

```ml
zero?
odd?
even?
positive?
negative?
end?
```

These ought to be self-explanatory, with the possible exception of *end?*

```ml
these are equivalent
let len xs = if (xs == []) then 0 else (1 + (len (tail xs)))
let len xs = if (end? xs) then 0 else (1 + (len (tail xs)))
```

microML supports lambda expressions and anonymous functions, with a Haskell-like syntax

```ml
let inc = \x -> x + 1
let inc x = x + 1

filter (\x -> x < 3) [1 to 10]
```

In the last example we can also see the use of ranges in lists. This works on numbers and chars, but does not support infinite lists.

Lists have the same syntax as Miranda and Haskell

```ml
let xs = ["hello","there"]
```

Everything in a list **must** be of the same type

```ml
let xs = ["hello", 'c']   -- this will not pass the typechecker!
```

## Comments

Line comments are introduced with -- 

Block comments start with (* and finish with *)

Comments can be nested.

## Numbers

Externally, microML has one number type, simply called Number (internally this is actually represented as integers and floats). microML also supports binary, octal and hex numbers using a similar syntax to erlang:

```ml
2#110
> 6 :: Number
8#777
> 511 :: Number
16#2bbad21
> 45853985 :: Number
2#110^16#F  -- upper and lowercase are accepted
> 470184984576 :: Number
```

# Syntax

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


# Syntax

## Declarations

All declaration must begin with a let

```ml
let x = 5
let fact n = if (zero? n) then 1 else (n * (fact (n-1)))
```

Similar to Scheme, there are a number (a small number) of builtin boolean tests ending with ?

```ml
zero?
odd?
even?
positive?
negative?
end?
```

These are surely all self-explanatory, with the possible exception of **end?** 

These are equivalent:

```ml
if (xs == [])
if (end? xs)
```
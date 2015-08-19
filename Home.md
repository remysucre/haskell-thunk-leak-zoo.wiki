#Thunk Leaks & Treatments

To enable strictness annotation, put `{-# LANGUAGE BangPatterns #-}` at top of source. 

##fibonacci w/ accumulating parameter

[`fib`](../tree/master/fib) demonstrates how a Fibonacci sequence implemented with accumulating parameters causes thunk leak: 

```
fib :: Int -> Integer -> Integer -> Integer
fib 0 _ b = b
fib n a b = fib (n - 1) b (a + b)
```

where `a` and `b` serve as accumulating parameters and will leak space if evaluated lazily. Add strictness before either `a` or `b` to fix. 

```
fib :: Int -> Integer -> Integer -> Integer
fib 0 _ b = b
fib n !a b = fib (n - 1) b (a + b)
```

##length w/ accumulating parameter

[`length`](../tree/master/length) demonstrates how a length function implemented with accumulating parameters causes thunk leak: 

```
f :: [a] -> Int -> Int
f [] c = c
f (x : xs) c = f xs (c + 1)
```

where `c` serve as accumulating parameters and will leak space if evaluated lazily. Add strictness on `c` to fix. 

```
f :: [a] -> Int -> Int
f [] c = c
f (x : xs) !c = f xs (c + 1)
```
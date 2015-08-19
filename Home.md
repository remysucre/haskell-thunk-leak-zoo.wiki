#Thunk Leaks & Treatments

To enable strictness annotation, put `{-# LANGUAGE BangPatterns #-}` at top of source. 

##fibonacci w/ accumulating parameter

[`fib`](../tree/master/fib) demonstrates how a Fibonacci sequence implemented with accumulating parameters causes thunk leak: 

```
fib 0 _ b = b
fib n a b = fib (n - 1) b (a + b)
```

![](https://raw.githubusercontent.com/remysucre/haskell-thunk-leak-zoo/master/fib/fib.jpg)

where `a` and `b` serve as accumulating parameters and will leak space if evaluated lazily. Add strictness before either `a` or `b` to fix. 

```
fib 0 _ b = b
fib n !a b = fib (n - 1) b (a + b)
```
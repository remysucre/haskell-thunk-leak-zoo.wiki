#Thunk Leaks & Treatments

To enable strictness annotation, put `{-# LANGUAGE BangPatterns #-}` at top of source. 

##fibonacci w/ accumulating parameter

[`fib`](../tree/master/fib) demonstrates how a Fibonacci sequence implemented with accumulating parameters causes thunk leak: 

```haskell
fib :: Int -> Integer -> Integer -> Integer
fib 0 _ b = b
fib n a b = fib (n - 1) b (a + b)
```

where `a` and `b` serve as accumulating parameters and will leak space if evaluated lazily. Add strictness before either `a` or `b` to fix. 

```haskell
fib :: Int -> Integer -> Integer -> Integer
fib 0 _ b = b
fib n !a b = fib (n - 1) b (a + b)
```

##length w/ accumulating parameter

[`length`](../tree/master/length) demonstrates how a length function implemented with accumulating parameters causes thunk leak: 

```haskell
f :: [a] -> Int -> Int
f [] c = c
f (x : xs) c = f xs (c + 1)
```

where `c` serve as accumulating parameters and will leak space if evaluated lazily. Add strictness on `c` to fix. 

```haskell
f :: [a] -> Int -> Int
f [] c = c
f (x : xs) !c = f xs (c + 1)
```

##lazy monad bind

In [`monad`](../tree/master/monad/). When threading data, e.g. a state, monads can cause thunk leak when `>>=` evaluates the threaded data lazily: 

```haskell
instance Monad Thunk where
  T (x, n) >>= f =
    let T (x', m) = f x
    in T (x', m + n)
  return x = T (x, 0)
```

where `n` in `T (x, n)` threads data along computation and can leak space. Add strictness to `x` and `n` to fix. 

```haskell
instance Monad Thunk where
  T (!x, !n) >>= f =
    let T (x', m) = f x
    in T (x', m + n)
  return x = T (x, 0)
```

##recursively defined data
[`recurse`](../tree/master/recurse): recursively defined data, usually infinite, can cause thunk leak: 

```haskell
u = 0 : go (head u) (tail u)
go a as = a + 1 : go (head as) (tail as)
```

where thunks of `+` operation builds up in `a + 1`. To fix, add strictness before `a`: 

```haskell
u = 0 : go (head u) (tail u)
go !a as = a + 1 : go (head as) (tail as)
```
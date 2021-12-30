## Defining external functions
```clj
(llvm/extern-fn puts (&i8) i32)
```

## Defining functions
```clj
(llvm/fn function-name () i32
  (i32 0)
)
```

Note: there is no `return` keyword (yet?), last value is returned automatically.

## Calling functions
```clj
(puts "Hello World!")
```

## Setting target triple(optional)
```clj
(llvm/target-triple "x86_64-pc-linux-gnu")
```

## Hello World!

Combining all of that it is possible to create a hello world program:
```clj
;; Hello World example

(llvm/target-triple "x86_64-pc-linux-gnu") ; optional

(llvm/extern-fn puts (&i8) i32)

(llvm/fn main () i32
  (puts "Hello World!")
  (i32 0)
)
```
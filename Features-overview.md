Defining external functions:
```clj
(llvm/extern-fn puts (&i8) i32)
```

Defining functions:
```clj
(llvm/fn main () i32
  (i32 0)
)
```

Calling functions:
```clj
(puts "Hello World!")
```

Setting target triple(optional):
```clj
(llvm/target-triple "x86_64-pc-linux-gnu")
```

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
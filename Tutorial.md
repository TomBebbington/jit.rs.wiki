Tutorial 1
----------
In this tutorial, we will build & compile this function:

```rust
fn mul_add(x: isize, y: isize, z: isize) -> isize {
    x * y + z
}
```

To use `jit.rs`, we have to import the crate and its contents:

`Cargo.toml`:
```toml
[dependencies]
...
jit = "*"
```

`main.rs`:
```rust
extern crate jit;
use jit::*;
```

This will link the `jit.rs` crate and import its contents.

Every program that uses `jit.rs` must create a context, because this is what holds all the compiled functions. 

```rust
fn main() {
    let context = Context::new();
}
```
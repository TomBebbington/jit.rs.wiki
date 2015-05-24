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
    let context = Context::<()>::new();
}
```

Now, let's construct the type signature we want our function as:

```rust
    let signature = get::<fn(isize, isize, isize) -> isize>();
```
The `get` function uses Rust generics to resolve a type signature and return it at zero cost. The signature holds the argument and return types, as well as guiding LibJIT on how to call it - this defaults to C / Rust without panics.

Now, if this were regular libjit, you would have to invoke the `jit_context_build_start` and `jit_context_build_end` methods before and after building the function's instructions. However, Rust's mutability rules let us skip this step and just require a mutable Context. Anyhow, let's make the actual function now:

```rust
    let function = UncompiledFunction::new(&mut context, &signature);
```

Now, we need to access the values representing the function's arguments. This is easy thanks to the `Index` trait, all you need to do to access the values `x`, `y` and `z` is the following:

```rust
    let x = &function[0];
    let y = &function[1];
    let z = &function[2];
```

All of these are of the type `&Val`, which represents a JIT value, whether it be the result of an instruction, a local variable, or something else entirely.

To compute the result of `x * y + z`, all we have to do is the following:

```rust
    let result = x * y + x;
```

This demonstrates the numeric operators that are implemented on JIT values / `&Val`, that are ridiculously easy to use. Now all we need to do is return the value:

```rust
    func.insn_return(result);
```

Every kind of LibJIT instruction can be constructed using the methods implemented by `UncompiledFunction`. Now, we just need to compile the function, then print the results of running it:

```rust
    function.compile().with(|func: extern fn((isize, isize, isize)) -> isize| {
        println!("{}", func((6, 5, 3)));
    });
```

The `compile` method on `UncompiledFunction` compiles it into machine code then returns the `CompiledFunction` that wraps it. Then, the `with` method on `CompiledFunction` simply runs the closure given with the machine code - this is a closure so nothing is leaked. The arguments of the function are given as a tuple because otherwise this bit would not be type-safe and would involve function transmutation - the greatest taboo for any Rust programmer.

When you run this code, you should see the number 33 (the result of 6 * 5 + 3) printed on the console. 
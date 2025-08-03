Welcome to the MoSa STD wiki!

# Usage
To use the library, download it with `mosaic` (or clone the git repo to your project, that's what `mosaic` does).
Add it in your `main.rs` file.
Also add the required bindings from the `mosastd` crate. (get it through the `mosastd` repo)

```rust
use mountain_sakura::prelude::*;

fn main() {
    MoSaRunner::new("./src/main.mosa")
       .add_lib("std", "./mosaic_libs/std"),
       .add_bindings(mosastd::bindings()),
       .run().unwrap();
     
}
```
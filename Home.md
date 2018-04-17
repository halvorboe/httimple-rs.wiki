Welcome to the httimple.rs wiki!

Usage:

```rust 

using extern crate httimple;

use httpimple.Server;

fn main() {
  let mut app = Server("127.0.0.1", 98080);
  app.listen("/", "Hello world!"); 
}

```

Congratulations, you now have a async server that returns ...
## Overview

* [[How to join over components, without requiring all of them?|How-to-join-over-components-without-requiring-all-of-them?]]

## How to join over components, without requiring all of them?

**Answer:** Only join the required ones plus the `Entities` and use `Storage::get` to retrieve the optional ones.

```rust
type SystemData = (Entities<'a>, ReadStorage<'a, Required>, ReadStorage<'a, Optional>);

fn run(&mut self, (ent, req, opt): Self::SystemData) {
    for (e, req) in (&*ent, &req).join() {
        let opt: Option<&Optional> = opt.get(e);

        // Use components here
    }
}
```
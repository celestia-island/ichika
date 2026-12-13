<img src="https://raw.githubusercontent.com/celestia-island/celestia-island.github.io/main/res/logos/ichika.webp" alt="ichika" />

[![License: SySL 1.0](https://img.shields.io/badge/license-SySL%201.0-blue)](./LICENSE)
[![Crates.io Version](https://img.shields.io/crates/v/ichika)](https://docs.rs/ichika)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/celestia-island/ichika/test.yml)

## Introduction

This is a helper library for automatically constructing a thread pool that communicates via message pipes. It is based on the `flume` library that is used to communicate between threads.

The name `ichika` comes from the character [ichika](https://bluearchive.wiki/wiki/ichika) in the game [Blue Archive](https://bluearchive.jp/).

> Still in development, the API may change in the future.

## Quick Start

```rust
let (request, response) = ichika::create_async_pool(
    async move |args| {
        Ok(ret.sth()?)
    }
).pipe(
    async move |args| {
        Ok(ret.sth()?)
    }
).run();
```

## License

Licensed under the [Synthetic Source License (SySL), Version 1.0](./LICENSE).

The releases already on crates.io (`0.1.0`, `0.1.1`) were published under Apache-2.0
and keep that licence; a registry entry cannot be amended after the fact. Everything
from the next release on is SySL-1.0.

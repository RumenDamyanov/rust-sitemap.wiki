## Laravel Rust

[Laravel Rust](https://laravel.com/rust) 0.1 is a separate framework. `rumenx-sitemap` does not depend on it, and this beta does not ship a service provider. The application adds the sitemap crate beside the framework it already uses.

Page titles, descriptions, and canonical links belong to Laravel Rust's head helpers, documented at [Head metadata](https://laravel.com/rust/docs/head). `with_head` does not build a sitemap file.

```rust
route
    .get("/", home::show)
    .with_head(laravel::head::Head::new().title("Home"));
```

The sitemap route returns the XML document and sets its content type. The shape follows the [responses](https://laravel.com/rust/docs/responses) and [routing](https://laravel.com/rust/docs/routing) guides for Laravel Rust 0.1.

### The application dependency

In the application's `Cargo.toml`, pin the beta. `cargo add` skips prereleases.

```toml
[dependencies]
rumenx-sitemap = "0.1.0-beta.1"
```

Leave the application's existing `laravel-rust` dependency as it is. Do not add `laravel-rust` to `rumenx-sitemap`.

The application must use the Rust version Laravel Rust requires. This sitemap crate itself stays on Rust 1.85.

### A route

```rust
use laravel::prelude::*;
use rumenx_sitemap::{ChangeFreq, Sitemap};

pub async fn show() -> Response {
    let mut sitemap = Sitemap::new();
    sitemap
        .add(
            "https://example.com/",
            None,
            Some(1.0),
            Some(ChangeFreq::Daily),
        )
        .expect("home page URL");
    sitemap
        .to_xml()
        .with_header("content-type", "application/xml; charset=utf-8")
}
```

Register it from `src/routes/web.rs`:

```rust
use laravel::prelude::*;

use crate::http::handlers::sitemap;

pub fn routes(route: &mut Router) {
    route.get("/sitemap.xml", sitemap::show);
}
```

`src/app.rs` already mounts that file for a normal Laravel Rust app:

```rust
Application::configure().with_routing(|routing, _| {
    routing.web(routes::web::routes);
})
```

Use `https://example.com` as the real origin of the site. A relative path such as `/about` is rejected.

### An adapter crate, later

A published adapter would be a third crate. It would depend on `laravel-rust` with `default-features = false`, implement `laravel::foundation::ServiceProvider`, and register the route from `register` with `app.routing().web(...)`. That is the pattern in the [package guide](https://laravel.com/rust/docs/packages). This beta does not publish that adapter, so an application route is the supported integration.

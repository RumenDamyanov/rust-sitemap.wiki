## Serving the file

`rumenx-sitemap` returns a `String`. It does not open a socket. Pick the content type in the application that sends the bytes.

| Method | Content type |
| --- | --- |
| `to_xml`, `to_google_news`, `SitemapIndex::to_xml` | `application/xml; charset=utf-8` |
| `to_txt` | `text/plain; charset=utf-8` |
| `to_html` | `text/html; charset=utf-8` |

### Write a file

```rust
use std::fs;
use std::path::Path;

use rumenx_sitemap::{ChangeFreq, Sitemap};

fn write_sitemap(path: &Path) -> Result<(), Box<dyn std::error::Error>> {
    let mut sitemap = Sitemap::new();
    sitemap.add(
        "https://example.com/",
        None,
        Some(1.0),
        Some(ChangeFreq::Daily),
    )?;
    fs::write(path, sitemap.to_xml())?;
    Ok(())
}
```

A cron job or a build step can call this. The crate does not schedule anything.

### Axum

Axum is not a dependency of this crate. An application that already uses Axum 0.7 or 0.8 can return the XML as a header-and-body pair:

```rust
use axum::routing::get;
use axum::Router;
use rumenx_sitemap::{ChangeFreq, Sitemap};

async fn sitemap() -> impl axum::response::IntoResponse {
    let mut sitemap = Sitemap::new();
    let xml = match sitemap.add(
        "https://example.com/",
        None,
        Some(1.0),
        Some(ChangeFreq::Daily),
    ) {
        Ok(sitemap) => sitemap.to_xml(),
        Err(error) => error.to_string(),
    };
    ([("content-type", "application/xml; charset=utf-8")], xml)
}

fn app() -> Router {
    Router::new().route("/sitemap.xml", get(sitemap))
}
```

Return a non-200 status from your own error type when `add` fails. A static URL that you wrote in source should not fail.

A Laravel Rust application is a different crate. That route is on [Laravel Rust](Laravel-Rust).

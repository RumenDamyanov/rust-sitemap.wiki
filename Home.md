## rumenx-sitemap

`rumenx-sitemap` builds sitemap documents in Rust. It writes XML, plain text, HTML, and Google News, plus a sitemap index. It checks URLs and priorities when you add them. It does not serve HTTP.

Repository: [RumenDamyanov/rust-sitemap](https://github.com/RumenDamyanov/rust-sitemap)

Crate: [rumenx-sitemap](https://crates.io/crates/rumenx-sitemap)

### Start here

- [Installation](Installation)
- [Quick start](Quick-Start)
- [Formats](Formats)
- [Examples](Examples)
- [Sitemap index](Sitemap-Index)
- [Validation](Validation)
- [Serving the file](Serving)
- [Laravel Rust](Laravel-Rust)
- [Development](Development)

### How this crate differs

- `Some(0.0)` is written as `<priority>0.0</priority>`. The Go package treats `0` as unset and omits the field.
- Locations must be absolute `http` or `https` URLs. PHP and npm can resolve a relative path against a base URL.
- Version 0.1 does not write RSS, ROR RDF, mobile sitemaps, or JSON sitemaps.
- There is no framework adapter. The caller writes the response. [Serving](Serving) shows a file and an Axum route. [Laravel Rust](Laravel-Rust) shows a route in a Laravel Rust 0.1 application.

The other sitemap packages are [php-sitemap](https://github.com/RumenDamyanov/php-sitemap), [npm-sitemap](https://github.com/RumenDamyanov/npm-sitemap), and [go-sitemap](https://github.com/RumenDamyanov/go-sitemap). The other Rust crates are [rust-feed](https://github.com/RumenDamyanov/rust-feed), [rust-calendar](https://github.com/RumenDamyanov/rust-calendar), [rust-vcard](https://github.com/RumenDamyanov/rust-vcard), and [rust-seo](https://github.com/RumenDamyanov/rust-seo). Each has its own API.

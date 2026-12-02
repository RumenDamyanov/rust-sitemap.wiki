## rumenx-sitemap

`rumenx-sitemap` builds sitemap documents in Rust. It writes XML, plain text, HTML, and Google News, plus a sitemap index. It checks URLs and priorities when you add them. It does not serve HTTP.

Repository: [RumenDamyanov/rust-sitemap](https://github.com/RumenDamyanov/rust-sitemap)

Crate: [rumenx-sitemap](https://crates.io/crates/rumenx-sitemap)

### Start here

- [Installation](Installation)
- [Quick start](Quick-Start)
- [Formats](Formats)
- [Sitemap index](Sitemap-Index)
- [Validation](Validation)
- [Development](Development)

### How this crate differs

- `Some(0.0)` is written as `<priority>0.0</priority>`. The Go package treats `0` as unset and omits the field.
- Locations must be absolute `http` or `https` URLs. PHP and npm can resolve a relative path against a base URL.
- Version 0.1 does not write RSS, ROR RDF, mobile sitemaps, or JSON sitemaps.
- There is no framework adapter. The caller writes the response.

The other sitemap packages are [php-sitemap](https://github.com/RumenDamyanov/php-sitemap), [npm-sitemap](https://github.com/RumenDamyanov/npm-sitemap), and [go-sitemap](https://github.com/RumenDamyanov/go-sitemap).

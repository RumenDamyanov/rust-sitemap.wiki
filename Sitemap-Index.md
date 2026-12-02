## Sitemap index

Use an index when the site needs more than one sitemap file.

```rust
use chrono::Utc;
use rumenx_sitemap::SitemapIndex;

let mut index = SitemapIndex::new();
index
    .add("https://example.com/sitemap-pages.xml", Some(Utc::now()))
    .unwrap();
index
    .add("https://example.com/sitemap-posts.xml", None)
    .unwrap();

let xml = index.to_xml();
```

Each location must be an absolute `http` or `https` URL. `lastmod` is omitted when it is `None`.

This crate does not split a large `Sitemap` into files for you. Build each file, write it, then add its public URL to the index.

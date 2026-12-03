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

```rust
use std::fs;

use chrono::Utc;
use rumenx_sitemap::{Sitemap, SitemapIndex};

fn write_index() -> Result<(), Box<dyn std::error::Error>> {
    let mut pages = Sitemap::new();
    pages.add("https://example.com/", None, Some(1.0), None)?;
    fs::write("public/sitemap-pages.xml", pages.to_xml())?;

    let mut posts = Sitemap::new();
    posts.add("https://example.com/blog/launch", None, Some(0.8), None)?;
    fs::write("public/sitemap-posts.xml", posts.to_xml())?;

    let mut index = SitemapIndex::new();
    index
        .add("https://example.com/sitemap-pages.xml", Some(Utc::now()))?
        .add("https://example.com/sitemap-posts.xml", Some(Utc::now()))?;
    fs::write("public/sitemap.xml", index.to_xml())?;
    Ok(())
}
```

The index locations are the public URLs, not the filesystem paths.

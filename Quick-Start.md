## Quick start

```rust
use chrono::Utc;
use rumenx_sitemap::{ChangeFreq, Sitemap};

let mut sitemap = Sitemap::new();
sitemap
    .add(
        "https://example.com/",
        Some(Utc::now()),
        Some(1.0),
        Some(ChangeFreq::Daily),
    )
    .unwrap();

let xml = sitemap.to_xml();
let text = sitemap.to_txt();
let html = sitemap.to_html();
```

`add` returns `Result`. A rejected URL leaves the sitemap unchanged. In a function that already returns `Result`, use `?`:

```rust
use rumenx_sitemap::{ChangeFreq, Sitemap};

fn xml() -> Result<String, rumenx_sitemap::Error> {
    let mut sitemap = Sitemap::new();
    sitemap.add(
        "https://example.com/blog",
        None,
        Some(0.8),
        Some(ChangeFreq::Weekly),
    )?;
    Ok(sitemap.to_xml())
}
```

More complete samples are on [Examples](Examples). Images, video, translations, and news use [`Item`](https://docs.rs/rumenx-sitemap/latest/rumenx_sitemap/struct.Item.html) and `add_item`. The fields are on [Formats](Formats).

A sitemap holds 50,000 URLs by default. `Sitemap::try_with_max_urls(1000)` sets a lower limit. Passing `0` returns an error.

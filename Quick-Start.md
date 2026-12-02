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

`add` returns `Result`. A rejected URL leaves the sitemap unchanged.

For images, video, translations, or news, build an [`Item`](https://docs.rs/rumenx-sitemap/latest/rumenx_sitemap/struct.Item.html) and pass it to `add_item`. The field list is on the [Formats](Formats) page.

A sitemap holds 50,000 URLs by default. `Sitemap::try_with_max_urls(1000)` sets a lower limit. Passing `0` returns an error.

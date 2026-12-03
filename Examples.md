## Examples

These examples use the library only. Serving the bytes is on [Serving](Serving) and [Laravel Rust](Laravel-Rust).

### A few static pages

```rust
use rumenx_sitemap::{ChangeFreq, Sitemap};

fn pages() -> Result<Sitemap, rumenx_sitemap::Error> {
    let mut sitemap = Sitemap::new();
    sitemap
        .add("https://example.com/", None, Some(1.0), Some(ChangeFreq::Daily))?
        .add(
            "https://example.com/about",
            None,
            Some(0.5),
            Some(ChangeFreq::Yearly),
        )?
        .add("https://example.com/archive", None, Some(0.0), None)?;
    Ok(sitemap)
}
```

`Some(0.0)` is written. `None` omits `<priority>`.

### Records you already have

Build absolute URLs before calling `add`. This crate does not join a path to a base URL.

```rust
use chrono::{DateTime, Utc};
use rumenx_sitemap::{ChangeFreq, Sitemap};

struct Page {
    path: &'static str,
    updated: DateTime<Utc>,
}

fn from_pages(pages: &[Page]) -> Result<String, rumenx_sitemap::Error> {
    let mut sitemap = Sitemap::new();
    for page in pages {
        let loc = format!("https://example.com{}", page.path);
        sitemap.add(&loc, Some(page.updated), Some(0.7), Some(ChangeFreq::Weekly))?;
    }
    Ok(sitemap.to_xml())
}
```

### One URL with images, a video, and another language

```rust
use rumenx_sitemap::{Image, Item, Sitemap, Translation, Video};

fn products() -> Result<String, rumenx_sitemap::Error> {
    let mut item = Item::new("https://example.com/products");
    item.title = Some("Products".to_owned());
    item.images.push(Image {
        url: "https://example.com/img/hero.jpg".to_owned(),
        title: Some("Hero".to_owned()),
        caption: None,
    });
    item.videos.push(Video {
        thumbnail_url: "https://example.com/thumb.jpg".to_owned(),
        title: "Clip".to_owned(),
        description: "A short clip".to_owned(),
        content_url: Some("https://example.com/clip.mp4".to_owned()),
        player_url: None,
        duration: Some(90),
    });
    item.translations.push(Translation {
        language: "fr".to_owned(),
        url: "https://example.com/fr/products".to_owned(),
    });

    let mut sitemap = Sitemap::new();
    sitemap.add_item(item)?;
    Ok(sitemap.to_xml())
}
```

`to_xml` adds the image, video, and xhtml namespaces only because this item needs them. A duration of `0` is left out.

### Google News

```rust
use chrono::Utc;
use rumenx_sitemap::{GoogleNews, Item, Sitemap};

fn news() -> Result<String, rumenx_sitemap::Error> {
    let mut item = Item::new("https://example.com/news/launch");
    item.news = Some(GoogleNews {
        site_name: "Example News".to_owned(),
        language: "en".to_owned(),
        publication_date: Utc::now(),
        title: "Launch".to_owned(),
        keywords: Some("launch, shop".to_owned()),
    });

    let mut sitemap = Sitemap::new();
    sitemap.add_item(item)?;
    Ok(sitemap.to_google_news())
}
```

`to_google_news` skips URLs that have no `news` value. `to_xml` still includes the news block on that URL.

### Text and HTML

```rust
let text = sitemap.to_txt();
let page = sitemap.to_html();
```

`to_txt` is one absolute URL per line. `to_html` uses `item.title` as the link text when it is set, and the URL otherwise.

### What a bad call looks like

```rust
let mut sitemap = rumenx_sitemap::Sitemap::new();
match sitemap.add("/about", None, Some(1.2), None) {
    Ok(_) => {}
    Err(error) => eprintln!("{error}"),
}
```

`/about` is rejected because it is not an absolute `http` or `https` URL. `1.2` would also be rejected. The sitemap is unchanged. The variants are on [Validation](Validation).

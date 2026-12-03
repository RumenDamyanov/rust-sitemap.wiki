## Validation

`add` and `add_item` return `rumenx_sitemap::Error` and do not store the item when a check fails.

| Error | When |
| --- | --- |
| `InvalidUrl` | The value is not an absolute `http` or `https` URL |
| `PriorityOutOfRange` | The priority is outside `0.0..=1.0`, or it is NaN or infinite |
| `TooManyUrls` | The sitemap already holds its maximum |
| `MaxUrlsZero` | `try_with_max_urls(0)` |
| `Required` | A video title, video description, translation language, news site name, news language, or news title is empty |

Relative URLs are rejected. The PHP and npm packages can join a relative path to a base URL. This crate does not.

`Some(0.0)` is a valid priority and is written to XML. The Go package uses `0` as the zero value for "not set" and omits it.

```rust
use rumenx_sitemap::{Error, Sitemap};

let mut sitemap = Sitemap::new();
assert!(matches!(
    sitemap.add("https://example.com/", None, Some(f64::NAN), None),
    Err(Error::PriorityOutOfRange)
));
assert!(sitemap.is_empty());
```

`try_with_max_urls(1)` stores the first accepted URL and returns `TooManyUrls(1)` for the next one. `try_with_max_urls(0)` returns `MaxUrlsZero` and does not build a sitemap.

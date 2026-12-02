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

## Formats

| Method | Result |
| --- | --- |
| `to_xml` | Sitemap protocol XML, with image, video, news, and xhtml namespaces only when an item needs them |
| `to_txt` | One absolute URL per line |
| `to_html` | A single HTML page that lists the URLs |
| `to_google_news` | A news sitemap. URLs without news metadata are omitted |

### XML fields

- `loc` is required and is an absolute `http` or `https` URL.
- `lastmod` is a `DateTime<Utc>` and is written as RFC 3339.
- `changefreq` is `always`, `hourly`, `daily`, `weekly`, `monthly`, `yearly`, or `never`.
- `priority` is omitted when it is `None`. `Some(0.0)` is written as `0.0`.

### Images

`Image` needs `url`. `title` and `caption` are optional.

### Video

`Video` needs `thumbnail_url`, `title`, and `description`. `content_url`, `player_url`, and `duration` are optional. A duration of `0` is omitted.

### Translations and alternates

`Translation` writes `xhtml:link` with `hreflang`. `Alternate` writes `xhtml:link` with an optional `media` value. Both need an absolute URL.

### Google News

`GoogleNews` needs `site_name`, `language`, `publication_date`, and `title`. `keywords` is optional. `to_xml` includes the news block on that URL. `to_google_news` emits only URLs that have news metadata.

RSS, ROR RDF, mobile sitemaps, and JSON sitemaps are not part of 0.1.

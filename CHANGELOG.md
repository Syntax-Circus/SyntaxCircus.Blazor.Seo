# Changelog

All notable changes to this project are documented here. Format loosely follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## Unreleased (0.1.11)

### Added

- `SeoHead.FollowLinks` (default `false`): with `NoIndex`, emits `noindex, follow` instead of `noindex, nofollow`. No effect on indexable pages.

## 0.1.10

### Added

- `SeoHead.OmitCanonical` (default `false`): omits `<link rel="canonical">` and `og:url`, for pages with no canonical address such as not-found or error pages. With the default, the same tags and attributes render in the same order (only insignificant whitespace before the canonical and `og:url` tags differs).
- `ItemListSchema` and `ItemListEntry`: schema.org `ItemList` with `ListItem` entries (`position`, `name`, `url`).

### Changed

- `OrganizationSchema.Description` is now `string?` with a `null` default (was `string` defaulting to `""`). Positional and named callers keep compiling and the constructor's binary signature is unchanged. Nullable-aware code that reads `Description` as non-null now gets a nullable warning.

### Fixed

- `OrganizationSchema` no longer emits `"description":""` when no description is supplied. `null`, empty and whitespace-only values are stored as `null` and omitted from the JSON.

## 0.1.9

### Fixed

- `JsonLd` (and `SeoHead` `StructuredData`) now render the literal `type="application/ld+json"` on server-rendered pages. The `+` was
  HTML-encoded as `&#x2B;`, which browsers accept but some SEO crawlers do not recognise as JSON-LD.

## 0.1.8

### Added

- `OrganizationSchema.SubOrganization` and `OrganizationSchema.ParentOrganization` (schema.org `subOrganization` / `parentOrganization`), appended as optional trailing parameters so existing positional callers keep compiling. Use these, not `SameAs`, to express parent/child brands: `sameAs` means "the same entity" (official profiles such as GitHub or LinkedIn), not "an organisation we own".

## 0.1.7

### Added

- `SeoHead.ChildContent`: extra head tags (for example `article:published_time` metas) now render inside `SeoHead`'s single `HeadContent`, after the Open Graph/Twitter tags and before the JSON-LD blocks. Blazor `HeadContent` is last-wins, so a page could not add its own head tags next to `<SeoHead>` without a second `HeadContent` replacing (or losing to) SeoHead's; consumers had to copy SeoHead's whole tag list. Output is unchanged when no child content is supplied.

## 0.1.6

### Security

- Fixed JSON-LD script breakout in `JsonLd` and `SeoHead` `StructuredData`. String values (titles, descriptions, names) containing
  `</script>` could close the `<script type="application/ld+json">` element and have the remainder parsed as HTML (XSS), or
  simply break the page. `<`, `>`, `&`, U+2028 and U+2029 are now emitted as `\u003c`, `\u003e`, `\u0026`, `\u2028` and `\u2029`; the
  output is still valid JSON and parses back to the original text.

### Added

- `JsonLdSerializer.Serialize(object)`: the public helper used by `JsonLd`, for consumers that emit JSON-LD themselves.

## 0.1.5

### Changed

- `ISeoUrlBuilder` is registered with `TryAddScoped`, so a consumer's own registration wins regardless of order
  (before or after `AddSyntaxCircusSeo`). See the multi-host note in the README.
- `SyntaxCircus.AspNetCore.Common` floor raised to 0.1.16.

## 0.1.4

### BREAKING CHANGES

- **Now depends on `SyntaxCircus.AspNetCore.Common` (>= 0.1.11)** for sitemap.xml, robots.txt, and canonical-host
  redirect. These primitives are no longer reimplemented in this package.
- **Removed types**: `SitemapEndpoint`, `RobotsTxtEndpoint`, `CanonicalHostMiddleware`, and this package's own
  `SitemapEntry` record are gone.
  - `SitemapEndpoint.MapSitemap` / `RobotsTxtEndpoint.MapRobotsTxt` are replaced by
    `SeoEndpointExtensions.MapSeoSitemap` / `MapSeoRobotsTxt`, which delegate to AspNetCore.Common's
    `MapSitemap`/`MapRobotsTxt` under the hood.
  - Callers now use `SyntaxCircus.AspNetCore.Common.SitemapEntry` (with `SitemapChangeFrequency` enum and
    `DateOnly? LastModified`) instead of this package's old `SitemapEntry(Url, LastModifiedUtc, ChangeFrequency:
    string, Priority)` record.
  - **Not just a type-shape change — the defaults produce sparser XML.** The old `SitemapEntry` defaulted
    `ChangeFrequency` to `"monthly"` and `Priority` to `0.5`, both non-null and always rendered. The new
    `SyntaxCircus.AspNetCore.Common.SitemapEntry` defaults `ChangeFrequency`/`Priority` to `null`, and its
    sitemap XML writer *omits* `<changefreq>`/`<priority>` entirely when they're null (`LastModified` works
    the same way — omitted when null). A mechanical port of `new SitemapEntry(url, date)` calls — dropping
    the old positional `ChangeFrequency`/`Priority` args because the new type made them optional too — silently
    produces sitemap entries missing those elements, not just a recompiled call site. Pass
    `SitemapChangeFrequency`/`Priority` explicitly if you want them present in the output.
  - `SeoServiceCollectionExtensions.UseCanonicalHost` is removed. Use the new
    `SeoServiceCollectionExtensions.UseSyntaxCircusSeo(app)`, which calls AspNetCore.Common's
    `UseCanonicalHostRedirect()` and `UseSearchIndexingHeaders()`.
  - **`MapSeoSitemap`/`MapSeoRobotsTxt` return `IEndpointRouteBuilder`, not a per-route builder — nothing is
    chainable off them anymore, and the named-endpoint registration is gone.** The old `SitemapEndpoint`/
    `RobotsTxtEndpoint` called `.WithName("SyntaxCircusSitemap")`/`.WithName("SyntaxCircusRobotsTxt")` on the
    endpoint they mapped, enabling `LinkGenerator`/`Url.RouteUrl(...)` lookups; AspNetCore.Common's
    `MapSitemap`/`MapRobotsTxt` don't do this and don't expose the per-route `IEndpointConventionBuilder` needed
    to add it back (they only use it internally for `.AllowAnonymous()`, then return the `endpoints` parameter
    itself). This also means `.CacheOutput(...)` can no longer be chained onto the result the way the README
    used to describe. Use the new `cacheDuration` parameter on both methods for response caching (sets
    `Cache-Control: public, max-age=...` directly) instead, and reference `/sitemap.xml`/`/robots.txt` by
    literal path rather than by route name if you need to link to them.
- **Canonical-host redirect semantics changed from deny-by-default to allow-by-default.** The old
  `CanonicalHostMiddleware` redirected *any* request host that didn't match `Seo:BaseUrl`'s host, except a
  hardcoded skip-list (localhost/127.\*/hosts containing "internal"). AspNetCore.Common's
  `UseCanonicalHostRedirect()` only redirects hosts you explicitly list in `CanonicalHost:LegacyHosts` — every
  other host, including ones you didn't anticipate, passes through untouched. If you relied on the old
  deny-by-default behavior, add your legacy/alternate hostnames to `CanonicalHost:LegacyHosts` explicitly; a
  bare `CanonicalHost:CanonicalHost` setting with no `LegacyHosts` entries will no longer redirect anything.
- `AddSyntaxCircusSeo(services, configuration)` now also calls `AddCanonicalHostRedirect(configuration)` and
  `AddSearchIndexing(configuration)` internally, binding the `"CanonicalHost"` and `"SearchIndexing"`
  configuration sections in addition to `"Seo"` and `"Support"`.

### Unchanged

- `SeoHead`, `JsonLd`, `Schemas.cs`, `ISeoUrlBuilder`/`SeoUrlBuilder`, `SeoOptions`, and `SiteSupportOptions` are
  untouched — this package continues to own the Blazor presentation layer (meta/OG/Twitter tags, JSON-LD,
  canonical URL resolution).

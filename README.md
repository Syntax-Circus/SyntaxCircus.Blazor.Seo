# SyntaxCircus.Blazor.Seo

[![Build](https://github.com/Syntax-Circus/SyntaxCircus.Blazor.Seo/actions/workflows/build.yml/badge.svg)](https://github.com/Syntax-Circus/SyntaxCircus.Blazor.Seo/actions/workflows/build.yml)
[![NuGet](https://img.shields.io/nuget/v/SyntaxCircus.Blazor.Seo.svg)](https://www.nuget.org/packages/SyntaxCircus.Blazor.Seo)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.txt)

SEO building blocks for Blazor Server marketing sites — meta/OG/Twitter tags, typed Schema.org JSON-LD, and a canonical URL builder. Sitemap.xml, robots.txt, and canonical-host redirect are thin wrappers over [`SyntaxCircus.AspNetCore.Common`](https://www.nuget.org/packages/SyntaxCircus.AspNetCore.Common), which this package depends on rather than reimplementing.

> **No support guaranteed.** Published as-is and maintained on a best-effort basis. Issues and PRs are welcome, but there's no SLA — fork it or vendor what you need if that's not enough.

> **Breaking change from previous versions:** `SitemapEndpoint`, `RobotsTxtEndpoint`, and `CanonicalHostMiddleware` are gone, replaced by `SeoEndpointExtensions` (`MapSeoSitemap`/`MapSeoRobotsTxt`) and AspNetCore.Common's canonical-host redirect. The canonical-host redirect is now an **allow-list** (`CanonicalHost:LegacyHosts`), not a deny-by-default redirect of every mismatched host. See [CHANGELOG.md](CHANGELOG.md) for details.

## Setup

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSyntaxCircusSeo(builder.Configuration); // binds "Seo", "Support", "CanonicalHost", "SearchIndexing"

var app = builder.Build();
app.UseSyntaxCircusSeo(); // canonical-host redirect + X-Robots-Tag search-indexing headers

app.MapSeoSitemap(
    staticEntries:
    [
        new SitemapEntry(builder.Configuration["Seo:BaseUrl"] + "/", DateOnly.FromDateTime(DateTime.UtcNow), SitemapChangeFrequency.Weekly, 1.0),
        new SitemapEntry(builder.Configuration["Seo:BaseUrl"] + "/about", DateOnly.FromDateTime(DateTime.UtcNow)),
    ],
    dynamicEntriesProvider: async (services, ct) =>
    {
        var catalog = services.GetRequiredService<IMyCatalogService>();
        return catalog.GetEntries().Select(e => new SitemapEntry($"{baseUrl}/items/{e.Slug}", DateOnly.FromDateTime(e.UpdatedAt))).ToArray();
    });

app.MapSeoRobotsTxt();
```

`SitemapEntry` and `SitemapChangeFrequency` come from `SyntaxCircus.AspNetCore.Common` — see that package for the full sitemap/robots.txt/canonical-host/search-indexing option surface (`CanonicalHost:CanonicalHost`, `CanonicalHost:LegacyHosts`, `SearchIndexing:BlockRobotsAndSitemap`, etc.).

## Configuration

| Section | Purpose | Owned by |
|---|---|---|
| `Seo` | `BaseUrl`, `SiteName`, `DefaultDescription`, `DefaultOgImage`, `DefaultLocale`, `TwitterHandle`, `LogoUrl`, `SameAs` | Blazor.Seo |
| `Support` | Optional site support/contact info — `Email`, `IssueTrackerUrl`, `IssueTemplateUrl`, `OwnerContactUrl`, `OwnerDisplayName` | Blazor.Seo |
| `CanonicalHost` | `CanonicalHost`, `LegacyHosts`, `ForceHttps`, `Permanent` | AspNetCore.Common |
| `SearchIndexing` | `BlockPageMetadata`, `RobotsDirective`, `BlockRobotsAndSitemap`, `ExcludedPaths` | AspNetCore.Common |

## Per-page meta tags

```razor
<SeoHead
    Title="Pricing"
    Description="Plans and pricing."
    RelativeUrl="/pricing"
    StructuredData="PageSchemas" />

@code {
    private IReadOnlyList<object> PageSchemas =>
    [
        new OrganizationSchema(
            Name: "Acme",
            Url: "https://acme.example",
            Logo: "https://acme.example/logo.png"),
        new BreadcrumbListSchema(
            [new BreadcrumbItem(1, "Home", "https://acme.example/"), new BreadcrumbItem(2, "Pricing", "https://acme.example/pricing")]),
    ];
}
```

To express a parent/child brand relationship, list the brands on the parent's schema with `SubOrganization` and point each product site back with `ParentOrganization`:

```csharp
// Parent site
new OrganizationSchema("Syntax Circus", "https://www.syntaxcircus.com/", "https://www.syntaxcircus.com/logo.png",
    SubOrganization: [new OrganizationReference("Organization", "Core Musica", "https://www.coremusica.com")]);

// Product site
new OrganizationSchema("Core Musica", "https://www.coremusica.com", "https://www.coremusica.com/logo.png",
    ParentOrganization: new OrganizationReference("Organization", "Syntax Circus", "https://www.syntaxcircus.com/"));
```

Use `SameAs` only for profiles of the same entity (GitHub, LinkedIn), never for a related organisation.

`SeoHead` sets the document title and fills in description, canonical link, robots directives, and Open Graph/Twitter tags from `SeoOptions` plus whatever you override per-page. Its optional `StructuredData` parameter renders each supplied object as a JSON-LD block in the document head. `JsonLd` remains available when you prefer to place a single schema directly; both accept typed records from `Schemas.cs` (`OrganizationSchema`, `WebSiteSchema`, `PersonSchema`, `CreativeWorkSchema`, `SoftwareApplicationSchema`, `BookSchema`, `BreadcrumbListSchema`, `ItemListSchema`, `FaqPageSchema`) or your own POCO. JSON-LD values are escaped so they cannot close the script element (`<`, `>`, `&`, U+2028 and U+2029 become `\uXXXX` escapes, and the JSON still parses back to the original text). If you emit JSON-LD yourself, use `JsonLdSerializer.Serialize(object)` to get the same safe output.

`OrganizationSchema.Description` is optional; `null`, empty and whitespace-only values are left out of the JSON-LD.

For a list page (a catalogue or an index of posts), describe the entries in display order with `ItemListSchema`:

```csharp
new ItemListSchema(
[
    new ItemListEntry(1, "First post", "https://acme.example/blog/first"),
    new ItemListEntry(2, "Second post", "https://acme.example/blog/second"),
]);
```

For pages with no canonical address, such as a not-found or error page, set `OmitCanonical` to leave out both `<link rel="canonical">` and `og:url`. It does not change the robots directive, so set `NoIndex` as well if the page should not be indexed:

```razor
<SeoHead Title="Page not found" NoIndex="true" OmitCanonical="true" />
```

`NoIndex` alone also tells crawlers not to follow the page's links. For a page that should stay out of search results but still pass crawlers on, such as a tag listing with one post, add `FollowLinks`:

```razor
<SeoHead Title="Posts tagged Rust" NoIndex="true" FollowLinks="true" />
```

To add extra head tags such as article metas, pass them as child content:

```razor
<SeoHead Title="@post.Title" OgType="article" RelativeUrl="@post.Path">
    <meta property="article:published_time" content="@post.PublishedAt.ToString("O")" />
    <meta property="article:tag" content="dotnet" />
</SeoHead>
```

Use child content rather than a second `HeadContent` on the page: Blazor `HeadContent` is last-wins, so another `HeadContent` would replace `SeoHead`'s tags instead of adding to them. Child content renders after the Open Graph/Twitter tags and before the JSON-LD blocks.

## Notes

- `MapSeoSitemap`/`MapSeoRobotsTxt` return `IEndpointRouteBuilder` — the same builder you called them on, passed straight through from AspNetCore.Common's `MapSitemap`/`MapRobotsTxt`, **not** a per-route `IEndpointConventionBuilder`. Nothing can be chained onto the result (no `.CacheOutput(...)`, `.WithName(...)`, etc.) — that per-route builder isn't exposed by AspNetCore.Common's API. Pass the `cacheDuration` parameter instead to set a `Cache-Control: public, max-age=...` response header directly, e.g. `app.MapSeoSitemap(entries, cacheDuration: TimeSpan.FromHours(1))`.
- Neither endpoint is registered under a route name (no `LinkGenerator`/`Url.RouteUrl(...)` support) — the previous versions' `.WithName("SyntaxCircusSitemap")`/`.WithName("SyntaxCircusRobotsTxt")` calls had nowhere to attach once mapping moved into AspNetCore.Common. Reference `/sitemap.xml`/`/robots.txt` by literal path if you need to link to them.
- `ISeoUrlBuilder` (injectable) resolves relative URLs against `Seo:BaseUrl` and can compute the canonical URL for the current request. `MapSeoRobotsTxt` uses it to auto-append the `Sitemap:` line. Register your own `ISeoUrlBuilder` to replace it; see Multi-host sites below.
- `SearchIndexing:BlockRobotsAndSitemap` (AspNetCore.Common) makes `MapSeoRobotsTxt` return a deny-all body and `MapSeoSitemap` return 404 — a single kill-switch for taking a site out of search indexing.

### Multi-host sites

`Seo:BaseUrl` is a single value. A site that serves several hostnames registers its own scoped `ISeoUrlBuilder` (typically wrapping `SeoUrlBuilder`, which is public), either before or after `AddSyntaxCircusSeo`. Since 0.1.5 the package registers its builder with `TryAddScoped`, so your registration wins in either order. `MapSeoRobotsTxt`'s `Sitemap:` line and `SeoHead`'s canonical URL and OG image then follow your builder. Resolve the host from the application's own data (for example the configured host-to-product mapping), never from the raw `Host` header.

## Contributing

Issues and pull requests are welcome:
- Keep changes focused, with a clear description of the behavior change.
- Match the existing code style (see `.editorconfig`).
- Call out any breaking changes to the public API in your PR description.

## License

MIT — see [LICENSE.txt](LICENSE.txt).

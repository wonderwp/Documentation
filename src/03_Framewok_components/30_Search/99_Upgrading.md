# Upgrading

Breaking changes introduced while preparing this package for release.

| Removed | Replacement |
|---|---|
| `WonderWp\Component\Search\Renderer\SearchResultSetRendererInterface` | none — unused, no migration needed |
| `WonderWp\Component\Search\Renderer\AbstractSearchResultSetRenderer` | none — unused, no migration needed |
| `WonderWp\Component\Search\Renderer\SearchResultsRenderer` | `SearchResultsRendererInterface` directly, as `SearchResultSetsRenderer` already does |

**/!\ Breaking: private and password-protected content no longer appears in search results for visitors who cannot read it.** A search used to return every `publish` and `private` post, with no check on `post_password`, regardless of who was searching. It now mirrors `WP_Query`:

- `private` posts are only included when the current visitor can read private posts for every post type being searched;
- password-protected posts are always excluded, for every visitor.

If a site relied on the old behaviour (for example an admin-only search screen that should still see everything), widen it back explicitly with the `wwp-search.post_search.searchable_post_status` filter — see [Searching posts with the fulltext engine](02_Searching_posts_with_the_fulltext_engine.md).

**/!\ Breaking: `AbstractSearchResult` is now declared `abstract`.** Code that instantiated it directly (instead of its empty subclass `SearchResult`, which is what the `wwp.search.result` factory has always built) now fails with a fatal error. Use `SearchResult`, or your own subclass, instead.

**Not breaking, but visible:** a result's title is now stripped of HTML and escaped before the search term is highlighted in it, and the highlight itself matches the term literally instead of as a regular expression. A title that contained markup (for example `<em>`) now renders as plain text; a search term with `#`, `(` or other PCRE metacharacters now matches itself instead of breaking the pattern.

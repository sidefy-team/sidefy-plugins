## X Posts Plugin

Follow public posts from one X account on your Nunc timeline, with the original publication time and a link to each post.

### Features

- Single-account subscription; duplicate the plugin to follow additional accounts independently
- Post titles of up to 64 characters, with the complete retrieved text in notes
- Post images when available and direct links to X
- Publication times displayed in your local time zone
- Direct HTML retrieval with separate handling of post text and quoted context
- Account-specific caches that expire at local midnight
- Merge posts by ID and preserve cached posts on empty, partial, or failed responses
- Refresh every 15 minutes with cached posts; retry uncached retrieval failures on the next plugin execution

### Configuration

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `username` | string | Yes | One X username, with or without `@` (e.g., `thsottiaux`). Do not enter a profile URL. |
| `aiTitle` | boolean | No | Default `false`. Set to `true` to generate concise titles from post content in the app's language using General AI. |

### How to Get and Configure the Username

1. Open the account's X profile, for example `https://x.com/thsottiaux`.
2. Copy the username from the URL and enter it in `username`.
3. Enable Network and Storage permissions for the plugin. No crawler service is required.

To follow another account, duplicate the plugin and change its username. To use `aiTitle`, configure General AI in Nunc and enable the plugin's AI permission. The plugin declares AI permission for this optional feature; when `aiTitle` is `false`, it makes no AI requests. AI Decision permission is not required.

### Display Format

```text
@username · First 64 characters of the post…

Complete retrieved post text
```

The account prefix and ellipsis do not count toward the 64-character limit. Titles are counted by Unicode code point. Short posts appear in full in both the title and notes. Click the event to open the original post on X.

With `aiTitle` enabled, the generated title replaces the text after `@username ·`, retaining the 64-character limit and complete notes. Quoted posts are labeled separately, and title generation prioritizes the author's own statement over quoted schedules. Missing titles are generated in one batch per refresh. Successful titles are cached by account, app language, and exact post text until local midnight. Failed or invalid responses fall back to the original text and can be retried on a later refresh. AI calls use your configured service and are subject to its costs and the plugin execution timeout.

### Notes

- Retains up to 30 recent posts exposed by the public profile; this is not a complete timeline or permanent archive.
- Long posts may be truncated by X before retrieval.
- Skips other authors and replies identified by the page's reply-context marker. Reply detection can vary with page format.
- Login restrictions or page changes may prevent retrieval. Failures are logged, and existing cached posts remain available until midnight. If no posts are cached, retrieval or parsing failures are reported as errors.

### Changelog

#### v0.2.4

- Parse public profile HTML directly, retaining post IDs and original publication times.
- Handle nested quoted posts without mixing navigation, scripts, or interaction counts into notes.
- Label quoted context and prioritize the author's own statement when generating AI titles.
- Refresh the post and title cache namespaces, retaining account isolation and local-midnight expiry.
- Report retrieval and parsing failures when no cached posts are available.
- Remove the crawler service requirement; Network and Storage remain required.

#### v0.2.3

- Add optional account attribution while preserving the existing title, notes, and source fields for older Nunc versions.
- Normalize account attribution to a single `@` prefix and omit empty values.

#### v0.2.2

- Add German, Spanish, French, Portuguese, and Russian runtime messages.

#### v0.2.1

- Lower the minimum app version to 2025.11.12, matching the historical Universal Web Monitor plugin with crawler, AI, and storage requirements.
- Use the sidefy runtime namespace for compatibility with older clients.

#### v0.2.0

- Add the optional `aiTitle` setting, disabled by default, using General AI to generate titles from post content.
- Cache successful titles and fall back to original text when generation fails.
- Accept the string boolean values supplied by the native plugin configuration editor.
- Slow-request fallback requires the accompanying Nunc engine update that reserves execution time after AI calls; older clients can still time out the entire plugin refresh.

#### v0.1.7

- Declare Network permission alongside Crawler and Storage.
- Preserve list items inside post bodies when separating timeline entries.
- Refresh the cache namespace to discard previously truncated posts.

#### v0.1.6

- Shorten post titles to 64 Unicode code points while keeping the complete retrieved text in notes.

#### v0.1.5

- Add the twitter tag for plugin discovery.

#### v0.1.4

- Set the plugin author to Nunc. to match the repository metadata convention.

#### v0.1.3

- Separate refresh intervals from daily cache expiry, following the GitHub Repository plugin.
- Merge posts by ID and preserve cached posts on failed, empty, or partial responses.

#### v0.1.2

- Publish the single-account X plugin with duplication support and no keyword filtering.
- Support profile posts with either an empty status link or an avatar at the beginning.
- Provide Chinese, English, Japanese, and Korean runtime messages.

# Persistent DataStore

By default, the SDK keeps bucketing decisions in memory only. This means each new session (JavaScript) or HTTP request (PHP) recalculates which variation a visitor sees. While the [MurmurHash algorithm](https://en.wikipedia.org/wiki/MurmurHash) ensures deterministic bucketing for the same visitor ID and configuration, changes to experience settings (adding/removing variations, adjusting traffic allocation) can shift a returning visitor to a different variation.

A persistent DataStore solves this by saving bucketing decisions to durable storage. Once a visitor is bucketed, subsequent sessions or requests read the stored assignment instead of recalculating it, keeping the visitor's experience consistent even when the project configuration changes.

Persistence also enables cross-request conversion attribution in PHP. For example, a visitor bucketed on page 1 can have a purchase tracked on page 3 and the SDK will correctly link the conversion to the original variation.

## The DataStore Interface

Both SDKs expect a DataStore with two methods:

| Method | Signature | Description |
|--------|-----------|-------------|
| `get` | `get(key): value` | Retrieve a value by key. When called without a key (JS only), return all stored data. |
| `set` | `set(key, value): void` | Store a value under the given key. |

In the JavaScript SDK, you pass any object implementing these two methods via the `dataStore` configuration option.

In the PHP SDK, the DataStore defaults to the PSR-16 `CacheInterface` provided via the `cache` option. This cache serves a dual purpose: it stores both the fetched project configuration (with a TTL controlled by `dataRefreshInterval`) and visitor bucketing data. You can optionally pass a separate `dataStore` to decouple visitor data from config caching.

## Visitor ID Continuity (PHP)

The SDK identifies visitors by the `$visitorId` you pass to `createContext()`. You are responsible for providing the same ID across requests. Common approaches:

- **Session ID** -- `session_id()` (works for web apps with PHP sessions)
- **Cookie** -- a persistent cookie with a unique visitor token
- **Authenticated user ID** -- for logged-in users

## How It Works Internally

Without a DataStore, bucketing decisions live only in memory. With a DataStore, the SDK reads from and writes to it via a `DataStoreManager` wrapper. On each bucketing call the SDK checks the DataStore first; if a stored decision exists for that visitor and experience, it is returned directly. Otherwise, the SDK calculates a new bucketing decision and writes it to the DataStore for future use.

In PHP, the default in-memory `ArrayCache` is replaced on each request, so bucketing is recalculated every time. Swapping in a persistent PSR-16 cache (Redis, Memcached, etc.) makes the first request calculate and store the decision, while subsequent requests for the same visitor read it from the cache and skip the computation.

See the SDK configuration options ([JS](https://github.com/convertcom/javascript-sdk/wiki/Configuration) | [PHP](https://github.com/convertcom/php-sdk/wiki/Configuration)) for the full list of initialization parameters, and the [visitor context guide](https://github.com/convertcom/android-sdk/wiki/visitor-context) for details on creating and managing visitor contexts.

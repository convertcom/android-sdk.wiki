# Android SDK Wiki — AI Agent Index

This index helps AI agents find the right documentation page without reading the entire wiki. **Read this file first, then load only the specific pages relevant to your task.**

## Page Origin

This wiki contains two types of pages:

- **Shared docs** (lowercase-hyphenated filenames) — Cross-SDK concept docs whose canonical source is the backend repo at `public/js/tracking/full-stack-docs/` (`concepts/` and `guides/` subdirs). They are identical in prose across the JavaScript, PHP, and Android SDK wikis. Do not edit them here — they are owned by the canonical source.
- **Android-specific docs** (CamelCase filenames) — Written for this SDK only: quickstart, installation, initialization, configuration, return types, code examples, offline behavior, tracking control, Google Play Data Safety, Java interop, and testing.

## Getting Started

| Page | When to read |
|------|-------------|
| [How Convert Works](how-convert-works) | High-level overview of the Convert platform and SDKs |
| [Architecture Overview](architecture-overview) | System architecture, module relationships, data flow |
| [Data Model Reference](data-model) | Entity relationships: Experience, Variation, Feature, Variable, Goal, Audience, Location |
| [Quickstart Overview](quickstart-overview) | Cross-SDK quickstart concepts before diving into Android-specific setup |
| [Requirements & Constraints](fullstack-constraints) | SDK limitations, environment requirements, known constraints |

## Android SDK Reference

| Page | When to read |
|------|-------------|
| [Quickstart](Quickstart) | Step-by-step Android setup and first experiment |
| [Installation](Installation) | Gradle dependency from Maven Central, JDK/SDK levels, R8, permissions |
| [Initialization](Initialization) | `ConvertSDK.builder(context)`, `onReady`, direct-data mode, event subscription |
| [Configuration Options](Configuration) | Full builder option reference |
| [Return Types & Models](ReturnTypes) | Kotlin models (`Variation`, `Feature`), enums (`FeatureStatus`, `GoalDataKey`, `LogLevel`), and feature-variable accessors |
| [Code Examples](CodeExamples) | Complete Kotlin and Java examples for all SDK methods |
| [Offline Behavior](OfflineBehavior) | SQLite event queue, WorkManager retry, network-aware flush |
| [Tracking Control](TrackingControl) | Consent: SDK-level toggle and per-call override |
| [Google Play Data Safety](DataSafety) | Data Safety form mapping for SDK-generated data |
| [Java Interop](JavaInterop) | Using the SDK from Java |

## Core Concepts (Shared)

| Page | When to read |
|------|-------------|
| [Experiences & Variations](experiences-and-variations) | A/B test structure, variation assignment, activation |
| [Feature Flags](feature-flags) | Feature flag evaluation, variable values, feature status |
| [Bucketing Algorithm](bucketing-algorithm) | Hash-based visitor assignment, traffic allocation, deterministic bucketing |
| [Rule Evaluation & Targeting](rule-evaluation) | Audience matching, location matching, scheduling rules |
| [Segments](segments) | Visitor segmentation logic and custom segments |
| [Data Management](data-management) | Data access layer, project config, entity lookups |
| [Event System](event-system) | Event pub/sub, lifecycle hooks, custom events |
| [API Communication & Tracking](api-communication) | HTTP communication, config fetching, event tracking, queue management |

## How-To Guides (Shared)

| Page | When to read |
|------|-------------|
| [Running Experiences](running-experiences) | End-to-end guide: activate experiments, get variations for a visitor |
| [Running Features](running-features) | Feature flag usage: evaluate flags, get variable values |
| [Tracking Conversions](tracking-conversions) | Goal tracking, conversion events, revenue tracking |
| [Visitor Context & Properties](visitor-context) | Visitor identification, custom properties, cross-session persistence |
| [Persistent DataStore](persistent-datastore) | Custom data store integration for visitor state persistence |
| [Troubleshooting](troubleshooting) | Common issues, debugging techniques, diagnostic steps |

## Contributing

| Page | When to read |
|------|-------------|
| [Testing](Testing) | Robolectric unit tests, direct-data mode, log capture |

## Android-Specific Notes

| Topic | Key difference from JS SDK |
|-------|---------------------------|
| Initialization | `ConvertSDK.builder(context).sdkKey("...").build()` — fluent Builder, no public constructor |
| Async model | Coroutine SDK scope; `onReady { ... }` gates the first decision call |
| HTTP | OkHttp via `OkHttpClientAdapter` |
| Visitor persistence | App-scoped UUID v4 in `SharedPreferences`; sticky decisions persist per visitor |
| Config cache | Last-good config cached to an internal-storage file for offline cold start |
| Offline queue | Durable SQLite queue + WorkManager exponential-backoff flush + `NetworkObserver` |
| Return types | Kotlin data classes (`Variation`, `Feature`) and enums; variables as `JsonElement` with scalar accessors |
| Java interop | `@JvmOverloads`, `@JvmStatic`, SAM-convertible `EventCallback fun interface` |

## Public API Surface (entry points)

```
ConvertSDK.builder(context): Builder
  Builder: sdkKey / sdkKeySecret / data / environment / configEndpoint /
           trackEndpoint / dataRefreshInterval / batchSize / releaseInterval /
           hashSeed / maxTraffic / excludeExperienceIdHash / logLevel /
           trackingEnabled / cacheLevel / rulesKeysCaseSensitive / rulesNegation
           -> build(): ConvertSDK
ConvertSDK
  ├── createContext() / createContext(visitorId) / createContext(visitorId, attributes)
  ├── onReady(callback)
  ├── on(event, EventCallback): SubscriptionToken / off(event, token | callback)
  └── setTrackingEnabled(bool) / isTrackingEnabled()
ConvertContext
  ├── runExperience(key, enableTracking=true): Variation?
  ├── runExperiences(enableTracking=true): List<Variation>
  ├── runFeature(key): Feature? / runFeatures(): List<Feature>
  ├── trackConversion(goalKey, goalData?, conversionSetting?)
  ├── hasGoal(goalKey): Boolean
  ├── setAttributes / setLocationProperties
  └── setDefaultSegments / setCustomSegments
```

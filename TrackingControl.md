# Tracking Control

Three independent axes control whether the SDK reports anything: an **SDK-level toggle**, a **per-call override**, and an **active preview** on a context. Use the first two to honor consent without losing your experiment logic — bucketing, rule evaluation, sticky persistence, and goal dedup keep working regardless of the tracking state. The third is a QA tool with wider reach: it silences visitor-state persistence as well.

## SDK-level toggle (dynamic)

```kotlin
sdk.setTrackingEnabled(false) // e.g. on consent withdrawal
// ...
sdk.setTrackingEnabled(true)  // e.g. on consent re-grant
val current = sdk.isTrackingEnabled()
```

When tracking is `false`, every bucketing/conversion enqueue is a no-op — events **are not** enqueued. This means:

- Events generated **while disabled** are lost — there is no silent buffer that replays on re-enable.
- Events already on the queue from **before** the disable continue flushing through the normal timer/batch mechanism.
- Re-enabling with `setTrackingEnabled(true)` only re-opens the gate for **subsequent** events; it does not recover events generated while disabled and does not force an immediate flush.

### Boot-time variant

Set the initial state at build time when consent is unknown at launch:

```kotlin
ConvertSDK.builder(context)
    .sdkKey("YOUR_SDK_KEY")
    .trackingEnabled(false) // start silent; flip on once consent resolves
    .build()
```

Flip it later with `sdk.setTrackingEnabled(true)`.

## Per-call override

Suppress the event for a specific decision call with `enableTracking = false`:

```kotlin
val variation = ctx.runExperience("homepage-redesign", enableTracking = false)
ctx.runExperiences(enableTracking = false)

// the feature calls take the same parameter
val feature = ctx.runFeature("checkout-banner", enableTracking = false)
ctx.runFeatures(enableTracking = false)
```

All four decision entry points take `enableTracking`. `runFeature` and `runFeatures` also take an
`experienceKeys` filter — see [Code Examples](CodeExamples).

When `enableTracking = false`, bucketing, audience rules, and sticky persistence still run — the visitor is bucketed and the decision is stored. Both *reporting* paths are suppressed together: the outbound network event **and** the in-process `bucketing` event. That is deliberate — an observer should not receive a bucketing signal for a call you explicitly asked to be silent.

## Preview (zero trace)

A context with an active preview reports nothing at all, and this axis reaches further than the other two. While `ConvertContext.setPreview(...)` is in effect on a context:

- no tracking events are enqueued,
- no in-process `bucketing` or `conversion` events fire,
- no sticky decision is written,
- no goal-tracked mark is written (so conversion dedup is not consumed),
- no segment snapshot is persisted.

That applies to **every** experience and goal on that context, not just the previewed one — other experiences still *decide* normally so the screen renders coherently, they simply leave no trace. A separate, non-preview context on the same `ConvertSDK` is unaffected and tracks as usual.

Preview is one-way for the lifetime of the context it was set on; there is no clear-preview call. See [Code Examples](CodeExamples#preview-a-specific-variation) and the shared [QA & Preview](qa-and-preview) guide.

## How the axes combine

The SDK-level toggle is an **AND gate** over the per-call flag: an event ships only when **both** are true. A per-call `enableTracking = false` therefore suppresses *this* event regardless of the SDK-level state. An active preview overrides both — nothing ships from that context either way.

| SDK-level | Per-call | Preview active? | Event shipped? |
|---|---|---|---|
| `true` | `true` (default) | no | Yes |
| `true` | `false` | no | No |
| `false` | `true` | no | No |
| `false` | `false` | no | No |
| any | any | **yes** | No — and no state is persisted either |

## Consent scenarios

| Scenario | What to do |
|---|---|
| Consent unknown at launch | `.trackingEnabled(false)` in the builder; flip to `true` after the consent dialog resolves. |
| Consent withdrawn mid-session | `sdk.setTrackingEnabled(false)`. The in-flight queue drains; new events stay silent. |
| Consent per-feature | Keep the SDK-level toggle `true` and pass `enableTracking = false` on the specific calls you want silent. |

## Relationship to the offline queue

Disabling tracking stops events from being **enqueued**. It does not flush or clear events already persisted offline — those continue through the normal delivery path. See [Offline Behavior](OfflineBehavior).

## Related pages

- [Configuration Options](Configuration) — the `trackingEnabled` builder option
- [Google Play Data Safety](DataSafety) — what data the SDK collects when tracking is on
- [Tracking Conversions](tracking-conversions) — the shared conversion concept doc

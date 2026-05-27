# Visitor Context & Properties

A `Context` ties all SDK actions to a specific visitor. A unique visitor ID is required for deterministic bucketing -- as long as the ID and experience configuration remain the same, bucketing stays consistent. To ensure consistency even when configuration changes, provide a [persistent DataStore](https://github.com/convertcom/android-sdk/wiki/persistent-datastore).

## Creating a User Context

```kotlin Kotlin
// First arg: the visitor's unique id. Second (optional): initial visitor
// attributes used for audience and segment evaluation.
val ctx = sdk.createContext(
    visitorId = "user-unique-id",
    attributes = mapOf(
        "country" to "US",
        "language" to "en",
    ),
)
```

The first argument is the visitor's unique ID. The second is an optional object of initial visitor properties used for audience and segment evaluation.

## Bucketing Attributes

Every context method that runs experiences or features accepts an optional attributes object. This table lists all supported properties:

| Property | Type | Description |
|----------|------|-------------|
| `locationProperties` | object / array | Key-value pairs used for evaluating experience locations |
| `visitorProperties` | object / array | Key-value pairs used for evaluating experience audiences (overwrites same keys from context creation) |
| `updateVisitorProperties` | boolean | Whether to permanently update in-memory visitor properties |
| `enableTracking` | boolean | Whether to track bucketing events immediately (default: `true`) |
| `environment` | string | Override environment for this call |
| `typeCasting` | boolean | Auto-convert feature variable values to the variable's defined type (default: `true`) |
| `experienceKeys` | string[] | Limit feature evaluation to specific experiences only |

```kotlin Kotlin
// Targeting inputs are applied to the context, then the experience is run.
ctx.setLocationProperties(mapOf("url" to "/pricing"))
ctx.setAttributes(mapOf("plan" to "pro"))
val variation = ctx.runExperience("experience-key", enableTracking = true)
```

## Visitor Properties

Visitor properties are key-value pairs used in audience evaluation and segment matching. They can be set at context creation, updated later, or passed inline with any experience/feature call.

### Update Visitor Properties

Permanently merges new properties into the visitor's existing properties.

```kotlin Kotlin
// setAttributes replaces the context's attribute map (it does not merge).
// Pass the full set you want, or merge yourself with `old + new`.
ctx.setAttributes(mapOf(
    "weather" to "rainy",
    "plan" to "enterprise",
))
```

### Inline Update

Visitor properties can also be updated inline when calling any experience or feature method by setting `updateVisitorProperties` to `true` in the attributes:

```kotlin Kotlin
ctx.setAttributes(mapOf("weather" to "rainy"))
val variation = ctx.runExperience("experience-key")
```

## Default Segments

Default segments are used for Convert reporting. Use `setDefaultSegments` to permanently update the visitor's default segments. Only the following properties are included in Convert Reports:

- `browser`
- `devices`
- `source`
- `campaign`
- `visitorType`
- `country`

```kotlin Kotlin
ctx.setDefaultSegments(mapOf(
    "country" to "US",
    "browser" to "chrome",
    "devices" to "desktop",
))
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| segments | object / array | Yes | Key-value pairs merged with the initial visitor properties |

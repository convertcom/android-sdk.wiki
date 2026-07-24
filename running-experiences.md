# Running Experiences

Running an experience evaluates a visitor against the experience's targeting rules (audiences and locations) and deterministically assigns them to a variation. The SDK uses the visitor's unique ID and a MurmurHash-based bucketing algorithm to ensure the same visitor always sees the same variation. On new experiments you can also ramp total traffic up or down without reshuffling anyone (see [Bucketing Algorithm](https://github.com/convertcom/android-sdk/wiki/bucketing-algorithm)); re-weighting the split between variations is the change that moves visitors.

Once bucketed, the returned `BucketedVariation` object tells you which variation the visitor was assigned to and what changes (feature flags, variables) are associated with it.

## Run a Single Experience

Evaluate a single experience by its unique key. Returns the bucketed variation if the visitor qualifies, or `null`/`undefined` if they do not.

```kotlin Kotlin
val variation = ctx.runExperience("experience-key")

// Targeting input is set on the context first, then the experience is run:
ctx.setLocationProperties(mapOf("url" to "/"))
ctx.setAttributes(mapOf("country" to "US"))
val targeted = ctx.runExperience("experience-key")
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| experienceKey | string | Yes | The experience's unique key |
| attributes | object | No | See [BucketingAttributes](#bucketingattributes) below |

**Returns:** `BucketedVariation` -- the assigned variation, or `null` if the visitor was not bucketed (rule mismatch, inactive experience, etc.). See [BucketedVariation](#bucketedvariation) below.

## Run All Active Experiences

Loop through every active experience in the project, evaluate targeting rules for each, and return the selected variation for every experience the visitor qualifies for.

Experiences are evaluated in configuration (creation) order — which matters when one experiment excludes another; see [Mutually Exclusive Experiments](https://github.com/convertcom/android-sdk/wiki/mutual-exclusion). With a debug token set, this call also evaluates draft and paused experiences; see [QA & Preview](https://github.com/convertcom/android-sdk/wiki/qa-and-preview).

```kotlin Kotlin
val variations = ctx.runExperiences()

// Evaluate without reporting the bucketing events:
val untracked = ctx.runExperiences(enableTracking = false)
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| attributes | object | No | See [BucketingAttributes](#bucketingattributes) below |

**Returns:** `Array<BucketedVariation>` -- one entry per experience the visitor was bucketed into.

## BucketingAttributes

Every context method that runs experiences or features accepts an optional attributes object. In PHP this is a `BucketingAttributes` DTO; in JavaScript it is a plain object.

| Property | Type | Description |
|----------|------|-------------|
| `locationProperties` | object | Key-value pairs used for evaluating experience locations |
| `visitorProperties` | object | Key-value pairs used for evaluating experience audiences (overwrites same keys from context creation) |
| `updateVisitorProperties` | boolean | Whether to permanently update in-memory visitor properties |
| `enableTracking` | boolean | Whether to track bucketing events immediately (default: `true`) |
| `environment` | string | Override environment for this call |

## BucketedVariation

The object returned when a visitor is successfully bucketed into an experience variation.

| Property | Type | Description |
|----------|------|-------------|
| `experienceId` | string | The experience ID |
| `experienceKey` | string | The experience key |
| `variationId` | string | The variation ID |
| `variationKey` | string | The variation key |
| `changes` | array | The variation changes (feature change data) |

See the [Data Model](https://github.com/convertcom/android-sdk/wiki/data-model) for the full type definition and how changes map to features.

## Complete Example

A full flow: initialize the SDK, create a user context, run an experience, and use the result.

```kotlin Kotlin
import com.convert.sdk.android.ConvertSDK

val sdk = ConvertSDK.builder(applicationContext)
    .sdkKey("YOUR_SDK_KEY")
    .build()

sdk.onReady {
    val context = sdk.createContext("user-unique-id")
    val variation = context.runExperience("experience-key")
    when (variation?.key) {
        "control" -> renderControl()
        "treatment" -> renderTreatment()
        null -> renderControl() // not ready / not bucketed / experience absent
    }
}
```

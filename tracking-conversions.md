# Tracking Conversions

Conversion tracking lets you record goal completions for visitors bucketed into experiences. The SDK evaluates the goal's configured triggering rules and sends conversion (and optionally transaction) events to the Convert tracking API.

## Basic Conversion Tracking

Track a goal conversion by passing its unique key:

```kotlin Kotlin
ctx.trackConversion("goal-key")
```

## Conversion Attributes

You can pass additional attributes to control rule matching, attach revenue data, and configure tracking behavior:

```kotlin Kotlin
import com.convert.sdk.core.model.GoalData
import com.convert.sdk.core.model.GoalDataKey
import kotlinx.serialization.json.JsonPrimitive

ctx.trackConversion(
    goalKey = "goal-key",
    goalData = listOf(
        GoalData(GoalDataKey.AMOUNT, JsonPrimitive(10.3)),
        GoalData(GoalDataKey.PRODUCTS_COUNT, JsonPrimitive(2)),
        GoalData(GoalDataKey.TRANSACTION_ID, JsonPrimitive("transaction-unique-id")),
    ),
    conversionSetting = mapOf("forceMultipleTransactions" to false),
)
```

### Attributes Reference

| Property | Type | Description |
|----------|------|-------------|
| `ruleData` | object / array | Key-value pairs used for goal rule matching. The conversion only fires if the rules match. |
| `conversionData` | array | Transaction data entries (see below). When present, the SDK sends both a conversion event and a transaction event. |
| `conversionSetting` | object / array | Tracking behavior overrides. Supports `forceMultipleTransactions` (boolean). |

### conversionData Keys

| Key | Type | Description |
|-----|------|-------------|
| `amount` | number | Order value |
| `productsCount` | number | Order quantity |
| `transactionId` | string or number | Unique transaction identifier |

The PHP, Ruby, and iOS SDKs also support `customDimension1` through `customDimension5` (`custom_dimension_1` … `custom_dimension_5` in Ruby) for additional custom data.

## Revenue Tracking

To report revenue, include `conversionData` with your conversion. At minimum, pass `amount` and `transactionId`:

```kotlin Kotlin
import com.convert.sdk.core.model.GoalData
import com.convert.sdk.core.model.GoalDataKey
import kotlinx.serialization.json.JsonPrimitive

ctx.trackConversion(
    goalKey = "purchase-completed",
    goalData = listOf(
        GoalData(GoalDataKey.AMOUNT, JsonPrimitive(99.99)),
        GoalData(GoalDataKey.PRODUCTS_COUNT, JsonPrimitive(3)),
        GoalData(GoalDataKey.TRANSACTION_ID, JsonPrimitive("txn-abc-123")),
    ),
)
```

When `conversionData` is present, the SDK sends **two events**: a conversion event and a transaction event containing the goal data. `transactionId` identifies that transaction event and belongs to it alone — it carries no meaning on the conversion event, and is only ever read from the transaction event.

## Force Multiple Transactions

By default, each goal fires **once per visitor per experience**. Subsequent calls to `trackConversion` for the same visitor and goal are silently ignored (deduplication).

For recurring transactions such as subscription renewals, override deduplication by setting `forceMultipleTransactions` to `true`:

```kotlin Kotlin
import com.convert.sdk.core.model.GoalData
import com.convert.sdk.core.model.GoalDataKey
import kotlinx.serialization.json.JsonPrimitive

ctx.trackConversion(
    goalKey = "subscription-renewal",
    goalData = listOf(
        GoalData(GoalDataKey.AMOUNT, JsonPrimitive(29.99)),
        GoalData(GoalDataKey.TRANSACTION_ID, JsonPrimitive("renewal-456")),
    ),
    conversionSetting = mapOf("forceMultipleTransactions" to true),
)
```

### Behavior Summary

| Scenario | Conversion Event | Transaction Event |
|----------|-----------------|-------------------|
| First trigger, no goal data | Sent | Not sent |
| First trigger, with goal data | Sent | Sent |
| Repeat trigger, no force | Not sent | Not sent |
| Repeat trigger, force=true, no goal data | Not sent | Not sent |
| Repeat trigger, force=true, with goal data | Not sent | Sent |

> **Note:** When `forceMultipleTransactions` is enabled on a repeat trigger, only the transaction event is sent (revenue is accumulated). The conversion event itself is still deduplicated -- it only fires once per visitor per experience.

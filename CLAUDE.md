# CLAUDE.md — Android SDK Wiki

This directory is the **published, public wiki** for the Android SDK. It contains two categories of pages.

## Shared Docs vs Android-Specific Docs

- **Shared docs** (lowercase-hyphenated filenames, e.g. `rule-evaluation.md`, `data-management.md`, `segments.md`, `bucketing-algorithm.md`, and everything listed under "Core Concepts (Shared)" / "How-To Guides (Shared)" in `AI_Index.md`) — **Do not edit these files here.** They are the cross-SDK concept docs whose canonical source lives in a private backend repo (path within that repo: `public/js/tracking/full-stack-docs/`, with `concepts/` and `guides/` subdirs). The same files appear in the JavaScript and PHP SDK wikis. Any edit made here will be overwritten when the backend sync is run against this wiki.

- **Android-specific docs** (CamelCase filenames, e.g. `Quickstart.md`, `Installation.md`, `Initialization.md`, `Configuration.md`, `ReturnTypes.md`, `CodeExamples.md`, `OfflineBehavior.md`, `TrackingControl.md`, `DataSafety.md`, `JavaInterop.md`, `Testing.md`) — These are Android-only and are edited directly in this wiki.

## Decision Rule Before Editing Anything

1. Check the filename.
   - Lowercase-hyphenated → shared → edit the canonical source in the backend repo (`public/js/tracking/full-stack-docs/`) instead, never here.
   - CamelCase → Android-specific → edit here.
2. `AI_Index.md` and this `CLAUDE.md` are wiki-specific and edited here.

## Backend Sync Status

As of this writing the backend sync workflow (`sync-to-wikis.yml`) targets only the JavaScript and PHP SDK wikis; the Android wiki is **not yet** in its target matrix. The shared docs in this wiki were copied from the canonical backend source with their relative links rewritten to this wiki's URLs. When the Android wiki is added to the backend sync, those shared docs will be regenerated and overwritten — so continue to treat them as read-only here.

## Writing Rules for Android-Specific Docs (Public Audience)

This wiki is **public**. The JavaScript and PHP SDK wikis are also public. The backend wiki and the backend repo are **private**. When writing or editing any Android-specific doc here:

1. **Never reference the private backend wiki or any private repo.** No links to `backend.wiki/*`, no "see the backend wiki for details." If the content is needed, inline it; otherwise omit.
2. **Never reference internal backend filesystem paths** (`backend/public/...`, `backend/apiDoc/...`, `backend/src/...`, etc.) — readers do not have that tree. Use Maven coordinates (`com.convert:sdk-android`), package names (`com.convert.sdk.android`, `com.convert.sdk.core.model`), and class/method names. For public specs, link to a known-valid URL.
3. **Never invent URLs.** Guessed GitHub wiki URLs are a common failure — org, repo, slug, and casing are all easy to get wrong. If you do not know a URL is correct, do not write it. Prefer the verified wiki URLs already used across these pages.
4. **Prefer package-level and class/method references over file paths and line numbers.** `com.convert.sdk.android.ConvertSDK.builder` ages better than a `packages/sdk/src/main/kotlin/...` path.
5. **Ground every API claim in the actual SDK.** Public types, method names, parameter names, defaults, and enum values must match the released `com.convert:sdk-android` API — not assumptions.

# CLAUDE.md — Android SDK Wiki

This directory is the **published, public wiki** for the Android SDK. It contains two categories of pages.

## Shared Docs vs Android-Specific Docs

- **Shared docs** (lowercase-hyphenated filenames, e.g. `rule-evaluation.md`, `data-management.md`, `segments.md`, `bucketing-algorithm.md`, `qa-and-preview.md`, `mutual-exclusion.md`, and everything listed under "Core Concepts (Shared)" / "How-To Guides (Shared)" in `AI_Index.md`) — **Do not edit these files here.** They are the cross-SDK concept docs whose canonical source lives in a private backend repo (path within that repo: `public/js/tracking/full-stack-docs/`, with `concepts/` and `guides/` subdirs). The same files appear in every Full Stack SDK wiki (JavaScript, PHP, Python, Ruby, Android, iOS). Any edit made here **will** be overwritten the next time the backend sync runs against this wiki — this has already happened at least once, so treat it as a certainty, not a risk.

- **Android-specific docs** (CamelCase filenames, e.g. `Quickstart.md`, `Installation.md`, `Initialization.md`, `Configuration.md`, `ReturnTypes.md`, `CodeExamples.md`, `OfflineBehavior.md`, `TrackingControl.md`, `DataSafety.md`, `JavaInterop.md`, `Testing.md`) — These are Android-only and are edited directly in this wiki.

## Decision Rule Before Editing Anything

1. Check the filename.
   - Lowercase-hyphenated → shared → edit the canonical source in the backend repo (`public/js/tracking/full-stack-docs/`) instead, never here.
   - CamelCase → Android-specific → edit here.
2. `Home.md`, `AI_Index.md`, `_Sidebar.md`, `_Footer.md`, and this `CLAUDE.md` are wiki-specific and edited here. Note the sync **does** additively inject newly-shared pages into `_Sidebar.md`; it never touches `Home.md` or `AI_Index.md`, so a new shared page needs a hand-added entry in both of those.

## Backend Sync Status

The backend sync workflow (`sync-to-wikis.yml`) **includes this wiki** in its target matrix, filtered to `kotlin` and `java` code blocks, and it runs on every push that touches the shared docs. Shared pages here are therefore live generated output, not a one-time copy — they are regenerated and overwritten on every sync, and links are rewritten to this wiki's URLs automatically.

Practical consequence: a shared page in this wiki is **read-only, permanently**. If an Android fact belongs on a shared page (a row in a cross-SDK comparison table, an Android code block), the change goes into the backend source and arrives here on the next sync. Editing it here loses the work silently — the sync reports success and the text is simply gone.

## Writing Rules for Android-Specific Docs (Public Audience)

This wiki is **public**. The JavaScript and PHP SDK wikis are also public. The backend wiki and the backend repo are **private**. When writing or editing any Android-specific doc here:

1. **Never reference the private backend wiki or any private repo.** No links to `backend.wiki/*`, no "see the backend wiki for details." If the content is needed, inline it; otherwise omit.
2. **Never reference internal backend filesystem paths** (`backend/public/...`, `backend/apiDoc/...`, `backend/src/...`, etc.) — readers do not have that tree. Use Maven coordinates (`com.convert:sdk-android`), package names (`com.convert.sdk.android`, `com.convert.sdk.core.model`), and class/method names. For public specs, link to a known-valid URL.
3. **Never invent URLs — and never write a link to a page in THIS wiki as a full URL.** Guessed GitHub wiki URLs are a common failure: org, repo, slug and casing are all easy to get wrong. Link to another page here by bare page name — `[Rule evaluation](rule-evaluation)`, `[Configuration](Configuration)`, anchors included (`[Configuration](Configuration#retries)`). GitHub resolves a bare name against the wiki it is rendering, so it looks and behaves exactly like the full URL for a reader on github.com, and it cannot carry a wrong org or repo because it names neither. It is also the only form that works for a reader inside a Claude session: this wiki ships inside the Convert Claude plugin as a read-only mirror, and a skill's link table routes an absolute URL to "external" — so the page sitting on disk beside it is never opened, and for the wikis whose source repo is private the fallback fetch returns 404. Only a link to a **different** wiki stays absolute (`https://github.com/convertcom/<repo>/wiki/<Page>`), because there a bare name would resolve inside this wiki and land on the wrong page. If you do not know an external URL is correct, do not write it.
4. **Prefer package-level and class/method references over file paths and line numbers.** `com.convert.sdk.android.ConvertSDK.builder` ages better than a `packages/sdk/src/main/kotlin/...` path.
5. **Ground every API claim in the actual SDK.** Public types, method names, parameter names, defaults, and enum values must match the released `com.convert:sdk-android` API — not assumptions.

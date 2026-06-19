---
name: building-boox-eink-apps
description: Use when building an Android app for an Onyx Boox e-ink tablet (Boox U7 or similar Onyx hardware) - covers the core e-ink mental model, Gradle/SDK setup, the Onyx Maven repo, safe file I/O on synced storage, and points to the pen/HWR/UI sub-skills. Start here for any Boox/Onyx/e-paper Android project.
---

# Building Boox E-Ink Apps

## Overview

Boox tablets run Android (10+, `minSdk 29`) but the display is **e-ink driven by an Onyx EPD controller**, not an LCD. The single load-bearing insight:

> **The firmware owns the screen.** In raw-drawing mode the e-ink controller paints ink directly at hardware latency, bypassing your app's render pipeline. The firmware renders *drawing* but **not erasing**, and a normal `Canvas`/`lockCanvas` repaint does not touch the firmware's raw-ink layer.

Treat e-ink as a different rendering substrate, not a slow LCD. None of the device-specific behaviour reproduces in an emulator — `TouchHelper.create` returns null off-device, so design every Onyx call to degrade gracefully (try/catch → null) and keep your real logic JVM-testable.

## Sub-skills (load when relevant)

- **REQUIRED for handwriting/drawing:** `onyx-pen-low-latency-ink` — TouchHelper raw drawing, the stroke lifecycle, the flush-the-pen-buffer pattern, erasing.
- **REQUIRED for handwriting→text:** `onyx-handwriting-recognition` — binding the on-device firmware MyScript engine via the undocumented `KHwrService` AIDL + protobuf wire format.
- **REQUIRED for any screen:** `eink-ui-design` — legibility, typography scale, touch targets, ghosting/refresh.

## Project setup

### 1. Onyx Maven repo (settings.gradle.kts)
Onyx SDKs are published **only** on their own repo — not Maven Central or Google. It's plain HTTP:

```kotlin
maven {
    url = uri("http://repo.boox.com/repository/maven-public/")
    isAllowInsecureProtocol = true
}
```

### 2. Dependencies (app/build.gradle.kts) — pinned, working versions
```kotlin
implementation("com.onyx.android.sdk:onyxsdk-device:1.3.2") {
    exclude(group = "com.android.support", module = "support-compat")
}
implementation("com.onyx.android.sdk:onyxsdk-pen:1.5.1") {
    exclude(group = "com.android.support", module = "support-compat")
    exclude(group = "com.android.support", module = "appcompat-v7")
    exclude(group = "com.onyx.android.sdk", module = "onyxsdk-geometry")
}
implementation("com.onyx.android.sdk:onyxsdk-base:1.8.3") {
    exclude(group = "com.android.support", module = "support-compat")
    exclude(group = "com.android.support", module = "appcompat-v7")
}
implementation("org.lsposed.hiddenapibypass:hiddenapibypass:6.1") // SDK calls hidden Android APIs
```
The `exclude` rules kill duplicate legacy support-library transitives. `hiddenapibypass` is mandatory — the SDK reflects into hidden APIs.

### 3. build config
```kotlin
android {
    compileSdk = 35
    defaultConfig { minSdk = 29; targetSdk = 35 }
    buildFeatures { compose = true; aidl = true } // aidl only if binding HWR
}
```

### 4. Secrets
Gitignored `local.properties` → inject into `BuildConfig` via `buildConfigField`. Never hardcode keys.

## Safe file I/O on synced storage

Boox apps often read/write files that a sync client (Obsidian LiveSync, Dropbox, etc.) watches concurrently.

- **Use `MANAGE_EXTERNAL_STORAGE` + direct `java.io.File`** against a user-configured absolute path — *not* the Storage Access Framework. SAF's document-tree friction isn't worth it; direct access is the confirmed-working Onyx pattern. Request the grant via the All-files-access settings intent.
- **Write-then-replace for atomic writes.** Write to a `{file}.tmp` sibling, then `renameTo()` over the original. A concurrent watcher must never observe a half-written file:
```kotlin
val tmp = File(path.parentFile, "${path.name}.tmp")
tmp.writeText(newContent)
return tmp.renameTo(path)   // atomic on the same filesystem
```
- **Single I/O owner.** Route all reads/writes through one repository; nothing else touches the filesystem.

## Testing strategy

Device-only bits (pen, EPD, firmware HWR) don't exist off-device. Keep parsers, formatters, stroke stores, hit-testing, and file logic as plain JVM code with unit tests — no emulator needed. The Onyx shims should be thin. (Add `org.json:json` to the test classpath; Android's bundled `JSONObject` is a stub that throws on the JVM.)

## Common mistakes

| Mistake | Reality |
|---|---|
| Drawing ink through Compose/Canvas | Too slow; use Onyx raw drawing (`onyx-pen-low-latency-ink`) |
| Expecting erased ink to vanish | Firmware doesn't render erasing — you must repaint (`onyx-pen-low-latency-ink`) |
| Assuming SDK is on Maven Central | It's only on `repo.boox.com` (plain HTTP) |
| Omitting `hiddenapibypass` | SDK reflection fails at runtime without it |
| SAF for vault files | Use `MANAGE_EXTERNAL_STORAGE` + `java.io.File` |
| Direct file overwrite while syncing | Use write-then-replace |
| Light grays / thin lines / animations | Wash out and ghost on e-ink (`eink-ui-design`) |

## Reference hardware

Boox U7 (Android 10+, `minSdk 29`). Reverse-engineering reference for the undocumented HWR bits: `jdkruzr/aragonite` (**GPL-3.0** — copying its source imposes copyleft; see `onyx-handwriting-recognition` for the recommended ML Kit alternative that avoids this).

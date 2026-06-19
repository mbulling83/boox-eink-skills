---
name: onyx-handwriting-recognition
description: Use when converting handwriting to text on-device on an Onyx Boox tablet. Covers the recommended first-principles path (Google ML Kit Digital Ink Recognition - officially supported, on-device, offline, free, no firmware internals) and the advanced fallback of binding the undocumented Boox firmware MyScript engine via the com.onyx.android.ksync / KHwrService AIDL service.
---

# Onyx Handwriting Recognition

## Overview

Two ways to turn captured strokes into text on a Boox device. **Prefer Approach A.** Approach B exists because Onyx publishes *no* documented HWR API (their SDK is pen capture only), so the only way to reach the native engine is undocumented — fragile and license-encumbered.

For the stroke-capture side (and the **flush-the-pen-buffer** step you must run before recognising, or the last stroke is missing), see `onyx-pen-low-latency-ink`.

## Approach A — Google ML Kit Digital Ink Recognition (recommended)

Officially supported, **on-device, offline, free**, and device-agnostic — it operates purely on an in-memory stroke list, so it touches **no Boox firmware, no hidden APIs, no reverse-engineered code**. Runs on any Android 10+ device including the U7. 300+ languages. Its `Ink → Stroke → Point` model maps almost 1:1 onto a `List<Pair<Float,Float>>` stroke model.

```kotlin
implementation("com.google.mlkit:digital-ink-recognition:19.0.0")
```

```kotlin
// One-time, gated on first run / a setting (~20 MB per language, then fully offline):
val model = DigitalInkRecognitionModelIdentifier.fromLanguageTag("en-US")!!
    .let { DigitalInkRecognitionModel.builder(it).build() }
RemoteModelManager.getInstance().download(model, DownloadConditions.Builder().build()).await()

// Per recognition — reuse your existing StrokePath = List<Pair<Float,Float>>:
val inkBuilder = Ink.builder()
for (stroke in strokes) {
    val sb = Ink.Stroke.builder()
    stroke.forEachIndexed { i, (x, y) -> sb.addPoint(Ink.Point.create(x, y, i * 10L)) } // synthesized ts is fine
    inkBuilder.addStroke(sb.build())
}
val recognizer = DigitalInkRecognition.getClient(DigitalInkRecognizerOptions.builder(model).build())
val context = RecognitionContext.builder()
    .setWritingArea(WritingArea(viewWidth, viewHeight))   // improves accuracy; you already track these
    .build()
val text = recognizer.recognize(inkBuilder.build(), context).await()
    .candidates.firstOrNull()?.text.orEmpty()
```

**Trade-offs:** one-time model download (network needed once, then offline); small AAR + a runtime-downloaded model (not bundled, so modest APK growth); accuracy is strong but may trail MyScript on very messy cursive — fine for short notes/bullets, and `WritingArea` + pre-context help; output may differ subtly from the native Notes app.

## Approach B — bind the firmware MyScript engine (advanced / fallback)

Drives the same engine the native Notes "Convert to Text" uses, with no model download and output identical to the device's own app. But it binds an **undocumented firmware AIDL service** whose transaction codes and protobuf field numbers must byte-match a specific firmware build — a Boox OTA can silently break it with no support channel.

> [!warning] Licensing
> The reference implementation for this (the AIDL stubs + protobuf encoder) is **`jdkruzr/aragonite`, which is GPL-3.0** (its README badge says MIT, but the `LICENSE` file and GitHub both report GPL-3.0). The AIDL contract and protobuf wire format are interoperability facts you may re-derive yourself, but **copying aragonite's source into your app imposes GPL-3.0 copyleft** on the whole app. Do not vendor it "as-is" into a proprietary/closed app. Prefer Approach A, which avoids this entirely.

If you still need it:
- Bind `ComponentName("com.onyx.android.ksync", "com.onyx.android.ksync.service.KHwrService")` (interface `IHWRService`); enable `buildFeatures { aidl = true }`.
- Init once: `HWRInputArgs { lang="en_US"; contentType="Text"; recognizerType="MS_ON_SCREEN"; viewWidth; viewHeight; isTextEnable=true }` → `svc.init(args, true, callback)`; mark ready on `recognizerActivated`.
- Encode strokes into the proprietary protobuf and pass it over shared memory as a `ParcelFileDescriptor` (write to `MemoryFile`, reflect hidden `getFileDescriptor()` — needs `hiddenapibypass` — then `ParcelFileDescriptor.dup(fd)`).
- Parse the JSON result: text at `result.label` (nested) or top-level `.label`; bail on an `exception` key.
- Full field-by-field wire format and encoder helpers: **hwr-wire-format.md** (re-derive rather than copy GPL source if licensing matters).

## Decision

| Need | Use |
|---|---|
| Default / new app / any license | **Approach A (ML Kit)** |
| Must match native Notes output exactly, or zero network ever | Approach B (accept fragility + GPL constraint) |

## Common mistakes

| Mistake | Fix |
|---|---|
| Last stroke not recognised | Flush the pen buffer first (`onyx-pen-low-latency-ink`) |
| Reaching for firmware binding by default | Use ML Kit unless you specifically need the native engine |
| Vendoring aragonite into a proprietary app | It's GPL-3.0 — re-derive the wire format or use ML Kit |
| Expecting an official Onyx HWR API | There isn't one — Onyx SDK is pen capture only |
| Bundling the ML Kit language model in the APK | It's downloaded at runtime; gate on first run |

**REQUIRED BACKGROUND:** `building-boox-eink-apps` and `onyx-pen-low-latency-ink`.

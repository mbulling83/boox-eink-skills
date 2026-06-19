---
name: onyx-handwriting-recognition
description: Use when converting handwriting to text on-device on an Onyx Boox tablet without licensing your own MyScript SDK. Covers binding the undocumented firmware MyScript engine via the com.onyx.android.ksync / KHwrService AIDL service, the reverse-engineered protobuf stroke wire format, and passing strokes over shared memory (ParcelFileDescriptor / MemoryFile).
---

# Onyx Handwriting Recognition (on-device MyScript)

## Overview

Boox firmware ships MyScript HWR (it powers the native Notes "Convert to Text"). You can drive it **on-device, offline, free** — no MyScript license, no bundled `.res` resources — by binding an **undocumented firmware AIDL service**. There is no public SDK for this; the contract and wire format were reverse-engineered by `jdkruzr/aragonite` (MIT). Vendor those stubs as-is.

> [!note]
> Recognition only — for diagrams/images or richer NLP you still need a cloud model. For the pen pipeline that produces strokes, see `onyx-pen-low-latency-ink` (and **flush the pen buffer before recognising**, or the last stroke is missing).

## The binding

- Package: `com.onyx.android.ksync`
- Service: `com.onyx.android.ksync.service.KHwrService`
- Interface: `IHWRService` (AIDL stub vendored under `app/src/main/aidl/com/onyx/android/sdk/hwr/service/`)
- Enable `buildFeatures { aidl = true }` in `app/build.gradle.kts`.

```kotlin
val intent = Intent().apply {
    component = ComponentName(
        "com.onyx.android.ksync",
        "com.onyx.android.ksync.service.KHwrService",
    )
}
context.applicationContext.bindService(intent, connection, Context.BIND_AUTO_CREATE)
```

## Flow

1. **Bind** the service (above). Handle bind failure → recognition unavailable (non-Onyx device).
2. **Init once** with `HWRInputArgs { lang="en_US"; contentType="Text"; recognizerType="MS_ON_SCREEN"; viewWidth; viewHeight; isTextEnable=true }`, via `svc.init(args, true, HWROutputCallback)`. Mark initialized when the callback reports `recognizerActivated`.
3. **Encode strokes** into the proprietary protobuf (see `hwr-wire-format.md`).
4. **Pass over shared memory** — the service expects a `ParcelFileDescriptor`, not a byte array. Write the protobuf into a `MemoryFile` and `dup()` its FD (reflection needed — see below).
5. **Parse the JSON result** — recognized text is at `result.label` (nested) or top-level `.label`; bail on an `exception` key.

```kotlin
private fun parseHwrResult(json: String): String = try {
    val obj = JSONObject(json)
    if (obj.has("exception")) "" else (obj.optJSONObject("result")?.optString("label") ?: obj.optString("label", ""))
} catch (e: Exception) { "" }
```

## Shared-memory FD (reflection)

`MemoryFile.getFileDescriptor()` is hidden, so reflect into it (works with `hiddenapibypass` from the base setup):

```kotlin
private fun createMemoryFilePfd(data: ByteArray): ParcelFileDescriptor? = try {
    val memFile = MemoryFile("hwr_input", data.size)
    memFile.writeBytes(data, 0, 0, data.size)
    val m = MemoryFile::class.java.getDeclaredMethod("getFileDescriptor").apply { isAccessible = true }
    val fd = m.invoke(memFile) as FileDescriptor
    ParcelFileDescriptor.dup(fd).also { memFile.close() }
} catch (e: Exception) { null }
```

## Wire format

The stroke payload is a hand-rolled protobuf with **no public schema**. Full field-by-field encoding (header fields, per-point pointer messages, varint/zigzag/fixed32 helpers) is in **hwr-wire-format.md** — load it when implementing the encoder. Key points: synthesize pressure = `0.5` and timestamps at fixed 10ms intervals per point (fine for recognition, inadequate for ink replay); event type per point is 0=start, 1=move, 2=end.

## Common mistakes

| Mistake | Fix |
|---|---|
| Last stroke not recognised | Flush the pen buffer first (`onyx-pen-low-latency-ink`) |
| Passing bytes directly to the service | It wants a `ParcelFileDescriptor` over `MemoryFile` |
| "Simplifying" the vendored AIDL/protobuf | It matches a closed-source byte layout exactly — don't; verify on real device |
| `aidl = true` missing | AIDL stubs won't compile |
| Expecting it to work on emulator | Firmware service is absent off-device — degrade gracefully |

**REQUIRED BACKGROUND:** `building-boox-eink-apps` (SDK setup, `hiddenapibypass`) and `onyx-pen-low-latency-ink` (stroke capture + flush).

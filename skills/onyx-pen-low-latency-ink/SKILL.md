---
name: onyx-pen-low-latency-ink
description: Use when implementing a low-latency handwriting or drawing canvas on Onyx Boox e-ink hardware, or when freshly-drawn strokes are missing from your data, erased ink stays visible on screen, or convert/save acts on stale strokes. Covers TouchHelper raw drawing, the stroke-delivery lifecycle, the flush-the-pen-buffer pattern, and e-ink erasing.
---

# Onyx Pen Low-Latency Ink

## Overview

On Boox, ink must be drawn by the **Onyx EPD controller at hardware latency**, not through Android's view/Compose pipeline (which lags badly on e-ink). The Onyx Pen SDK's `TouchHelper` "raw drawing" mode hands rendering of the live wet stroke to the firmware. Your app only stores completed strokes for redraw.

**Three consequences that cause real bugs:**
1. Stroke data arrives in your callback **only after the stylus lifts** — and **only while raw drawing is disabled**. Until then ink is on screen but *not in your data*.
2. The firmware renders *drawing* but **not erasing** — you own the redraw after any erase.
3. A plain `lockCanvas`/`Canvas` repaint does **not** clear the firmware's raw-ink layer. You must toggle raw drawing off → repaint → on.

## Setup

Host the canvas in a `SurfaceView` (never a Compose Canvas; wrap in `AndroidView` if using Compose). Create `TouchHelper` after the surface is valid:

```kotlin
touchHelper = try {
    TouchHelper.create(this, rawInputCallback).apply {
        setLimitRect(Rect(0, 0, width, height), ArrayList())
        setStrokeStyle(penType.strokeStyle)   // TouchHelper.STROKE_STYLE_FOUNTAIN / PENCIL / MARKER / CHARCOAL
        setStrokeWidth(strokeWidth)            // e.g. 4f
        setStrokeColor(Color.BLACK)
        openRawDrawing()
        setRawDrawingEnabled(true)
    }
} catch (e: Throwable) {
    null   // non-Onyx hardware (emulator/CI) — app still runs, just can't ink
}
```

Everything downstream MUST tolerate a null `TouchHelper`.

## The stroke lifecycle

```kotlin
private val rawInputCallback = object : RawInputCallback() {
    override fun onRawDrawingTouchPointListReceived(plist: TouchPointList) {
        val stroke = plist.points.map { it.x to it.y }   // completed stroke, fires on lift
        if (stroke.size < 2) return
        if (isEraserActive) eraseWithPoints(stroke)
        else { currentStrokes.add(stroke); onStrokeFinished(stroke) }
    }
    override fun onRawErasingTouchPointListReceived(plist: TouchPointList?) {
        plist?.points?.map { it.x to it.y }?.let { eraseWithPoints(it) }  // stylus side-button
    }
}
```

A minimal stroke model is enough: `typealias StrokePath = List<Pair<Float, Float>>`.

## The flush-the-pen-buffer pattern (the #1 gotcha)

Strokes reach your callback **only when raw drawing is disabled**. So the stroke the user *just* wrote is on screen but absent from your data until something toggles raw drawing. Any action that reads strokes — Convert, Save, Erase, navigate away — must **flush first** by toggling off→on. Delivery is synchronous: the pending stroke arrives via the callback before the toggle returns.

```kotlin
/** Forces the firmware to deliver any buffered stroke, then returns the full list. */
fun flushAndGetStrokes(): List<StrokePath> {
    touchHelper?.let { it.setRawDrawingEnabled(false); it.setRawDrawingEnabled(true) }
    return currentStrokes.toList()
}
```

> [!warning]
> Without flushing, "Convert" right after writing recognises nothing, and "Save" drops the last stroke. Always `flushAndGetStrokes()` before acting on ink.

## Repaint that clears the raw-ink layer

The firmware composites raw ink on its own hardware layer that a plain repaint ignores. To make erased/converted/reloaded ink actually update on screen, toggle raw drawing off (reveals the normal canvas), repaint, then re-enable:

```kotlin
private fun repaintClearingRawLayer() {
    val helper = touchHelper ?: return redrawExistingStrokes(holder)
    helper.setRawDrawingEnabled(false)
    redrawExistingStrokes(holder)        // your own Canvas repaint of surviving strokes
    helper.setRawDrawingEnabled(true)
}
```

## Erasing

```kotlin
private fun eraseWithPoints(erasePoints: List<Pair<Float, Float>>) {
    val remaining = removeErasedStrokes(currentStrokes, erasePoints, ERASE_RADIUS) // ERASE_RADIUS ~20f
    if (remaining.size != currentStrokes.size) {
        currentStrokes.clear(); currentStrokes.addAll(remaining)
        repaintClearingRawLayer()        // firmware won't visually erase — we must
        onStrokesErased(remaining)
    }
}
```

Use **whole-stroke erase** (remove any stroke with a point within `ERASE_RADIUS` of an erase point) — far simpler than pixel-level partial erase and reads fine on e-ink. Prefer the stylus side-button (`onRawErasingTouchPointListReceived`) over a UI eraser mode; it matches native Boox behaviour and removes mode state.

## Common mistakes

| Mistake | Fix |
|---|---|
| Convert/Save misses the last stroke | `flushAndGetStrokes()` (toggle off→on) before reading |
| Erased ink still visible on screen | `repaintClearingRawLayer()` after mutating strokes |
| Live ink lags | You're rendering through Compose/Canvas — use raw drawing |
| Crash on emulator | `TouchHelper.create` throws off-device — wrap in try/catch → null |
| Drawing your own ink under the live stroke | Don't repaint while raw drawing is enabled; it double-draws |

**REQUIRED BACKGROUND:** `building-boox-eink-apps` (SDK/Gradle setup). For handwriting→text see `onyx-handwriting-recognition`.

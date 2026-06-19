# KHwrService Protobuf Wire Format

Reverse-engineered (no public schema); the original reverse-engineering is in `jdkruzr/aragonite`, which is **GPL-3.0** (not MIT — its README badge is wrong). The wire format itself is interoperability information, but **aragonite's source code is GPL-3.0** — if app licensing matters, re-derive/re-implement the encoder from this spec rather than copying their Kotlin. Consider whether [ML Kit Digital Ink Recognition](SKILL.md) (Approach A) removes the need for this path entirely.

The recognizer expects strokes encoded as a flat protobuf written into a `MemoryFile` and passed as a `ParcelFileDescriptor`. It matches a closed-source byte layout — verify against a real device if changing anything.

## Top-level message

| Field | Wire type | Value |
|---|---|---|
| 1 | 2 (length-delimited) | language string, e.g. `"en_US"` |
| 2 | 2 | content type, e.g. `"Text"` |
| 4 | 2 | recognizer type, e.g. `"MS_ON_SCREEN"` |
| 5 | 5 (fixed32) | view width (float) |
| 6 | 5 (fixed32) | view height (float) |
| 10 | 0 (varint) | text enable = `1` |
| 15 | 2 (length-delimited) | repeated — one encoded **pointer** message per point |

## Pointer message (repeated, field 15)

| Field | Wire type | Value |
|---|---|---|
| 1 | 5 (fixed32) | x (float) |
| 2 | 5 (fixed32) | y (float) |
| 3 | 0 (varint, zigzag) | timestamp (ms) |
| 4 | 5 (fixed32) | force/pressure (float) — fixed `0.5f` |
| 5 | 0 (varint, zigzag) | pointer id — `0` |
| 6 | 0 (varint) | event type: `0`=stroke start, `1`=move, `2`=stroke end |
| 7 | 0 (varint) | pointer type — `0` (pen) |

## Encoder

```kotlin
private fun buildProtobuf(strokes: List<StrokePath>, viewWidth: Float, viewHeight: Float): ByteArray {
    val out = ByteArrayOutputStream()
    writeTag(out, 1, 2); writeString(out, "en_US")
    writeTag(out, 2, 2); writeString(out, "Text")
    writeTag(out, 4, 2); writeString(out, "MS_ON_SCREEN")
    writeTag(out, 5, 5); writeFixed32(out, viewWidth)
    writeTag(out, 6, 5); writeFixed32(out, viewHeight)
    writeTag(out, 10, 0); writeVarint(out, 1)

    for (stroke in strokes) {
        if (stroke.isEmpty()) continue
        for ((i, point) in stroke.withIndex()) {
            val eventType = when (i) {
                0 -> 0
                stroke.size - 1 -> 2
                else -> 1
            }
            val pointerBytes = encodePointerProto(
                x = point.first, y = point.second,
                t = i * 10L,          // synthesized 10ms cadence
                f = 0.5f,             // fixed pressure
                pointerId = 0, eventType = eventType, pointerType = 0,
            )
            writeTag(out, 15, 2); writeBytes(out, pointerBytes)
        }
    }
    return out.toByteArray()
}

private fun encodePointerProto(
    x: Float, y: Float, t: Long, f: Float,
    pointerId: Int, eventType: Int, pointerType: Int,
): ByteArray {
    val o = ByteArrayOutputStream()
    writeTag(o, 1, 5); writeFixed32(o, x)
    writeTag(o, 2, 5); writeFixed32(o, y)
    writeTag(o, 3, 0); writeVarint(o, zigzag(t))
    writeTag(o, 4, 5); writeFixed32(o, f)
    writeTag(o, 5, 0); writeVarint(o, zigzag(pointerId.toLong()))
    writeTag(o, 6, 0); writeVarint(o, eventType.toLong())
    writeTag(o, 7, 0); writeVarint(o, pointerType.toLong())
    return o.toByteArray()
}
```

## Low-level helpers

```kotlin
private fun writeTag(o: ByteArrayOutputStream, field: Int, wireType: Int) =
    writeVarint(o, ((field shl 3) or wireType).toLong())

private fun writeVarint(o: ByteArrayOutputStream, valueIn: Long) {
    var value = valueIn
    while (true) {
        val b = (value and 0x7F).toInt()
        value = value ushr 7
        if (value == 0L) { o.write(b); return }
        o.write(b or 0x80)
    }
}

// protobuf zigzag for signed varints
private fun zigzag(v: Long): Long = (v shl 1) xor (v shr 63)

private fun writeFixed32(o: ByteArrayOutputStream, f: Float) {
    val bits = java.lang.Float.floatToIntBits(f)
    o.write(bits and 0xFF); o.write((bits ushr 8) and 0xFF)
    o.write((bits ushr 16) and 0xFF); o.write((bits ushr 24) and 0xFF)
}

private fun writeBytes(o: ByteArrayOutputStream, bytes: ByteArray) {
    writeVarint(o, bytes.size.toLong()); o.write(bytes)
}

private fun writeString(o: ByteArrayOutputStream, s: String) = writeBytes(o, s.toByteArray(Charsets.UTF_8))
```

## AIDL arg classes

`HWRInputArgs` is a hand-marshalled `Parcelable` matching the service's expected byte layout (field order: `inputData` Parcelable, `pfd` Parcelable, `content` String). The official `onyxsdk-*` AAR does not expose it. Vendor it from aragonite alongside `IHWRService.aidl`, `HWROutputArgs`, and `HWROutputCallback`.

# Boox E-Ink Skills

A set of [Claude Code](https://claude.com/claude-code) skills for building **Android apps on Onyx Boox e-ink tablets** (Boox U7 and similar Onyx hardware, Android 10+).

These codify hard-won, on-device-tested knowledge that a general model is otherwise unsure about — the exact Onyx SDK setup, the low-latency pen pipeline and its non-obvious gotchas, on-device handwriting recognition, and e-ink-specific UI tuning.

## Skills

| Skill | What it covers |
|---|---|
| **building-boox-eink-apps** | Start here. The e-ink mental model ("the firmware owns the screen"), the Onyx Maven repo + pinned SDK versions, `hiddenapibypass`, safe file I/O on synced storage (write-then-replace), and an index to the others. |
| **onyx-pen-low-latency-ink** | `TouchHelper` raw-drawing mode, the stroke-delivery lifecycle, the **flush-the-pen-buffer** pattern (strokes only reach your data when raw drawing is disabled), and e-ink erasing (`repaintClearingRawLayer`). |
| **onyx-handwriting-recognition** | Driving the on-device firmware MyScript engine via the undocumented `KHwrService` AIDL service, the reverse-engineered protobuf stroke wire format, and passing strokes over shared memory (`MemoryFile` / `ParcelFileDescriptor`). |
| **eink-ui-design** | Legibility (contrast, line/dot weights), typography scaling (~1.3–1.4×), stylus touch-target sizing (≥48dp), refresh/ghosting behaviour, and avoiding animation. |

## Install (as a Claude Code plugin)

```
/plugin marketplace add mbulling83/boox-eink-skills
/plugin install boox-eink-skills@boox-eink-skills
```

Or just copy the directories you want from `skills/` into `~/.claude/skills/`.

## Why these exist

Most of this is invisible in an emulator and undocumented publicly. The single load-bearing insight: **on Boox, the e-ink controller renders ink directly at hardware latency, bypassing your app's render pipeline.** It renders *drawing* but not *erasing*, and ordinary `Canvas` repaints don't touch its raw-ink layer — so the whole pen/erase/recognise flow needs deliberate handling. These skills capture those patterns and the exact API surface.

Extracted from a real app: an Obsidian daily-note + handwriting-canvas app for the Boox U7.

## Credits & licence

The handwriting-recognition skill documents an approach that binds an **undocumented Onyx firmware service**. The AIDL contract and protobuf wire format it describes were reverse-engineered by [`jdkruzr/aragonite`](https://github.com/jdkruzr/aragonite) (MIT) — full credit to that project for the original reverse-engineering.

These skills are released under the [MIT Licence](LICENSE).

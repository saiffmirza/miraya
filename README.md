# Miraya

> A calm, editorial photo editor for iOS.

<p align="center">
  <img src="screenshots/hero.png" alt="Miraya hero" width="320" />
</p>

---

## What it is

Miraya is a SwiftUI iOS app for casual creators, photographers, and content makers who want their photos to feel beautiful without the cognitive load of a professional tool. Fewer knobs, more taste.

It's currently in active solo development. The goal is a paid product with a free Instagram preview feature as the hook.

---

## Demo

<table>
  <tr>
    <td align="center">
      <img src="screenshots/home.png" width="220" /><br/>
      <sub>Home — edge-to-edge grid, floating sage header</sub>
    </td>
    <td align="center">
      <img src="screenshots/edit.png" width="220" /><br/>
      <sub>Editor — 14 adjustments, presets, live preview</sub>
    </td>
    <td align="center">
      <img src="screenshots/before-after.png" width="220" /><br/>
      <sub>Before / after — non-destructive editing</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="screenshots/feed.png" width="220" /><br/>
      <sub>Instagram feed preview — drag to reorder</sub>
    </td>
    <td align="center">
      <img src="screenshots/settings.png" width="220" /><br/>
      <sub>Three themes — Golden Hour, Morning Light, Evening Studio</sub>
    </td>
    <td align="center">
      <img src="screenshots/presets.png" width="220" /><br/>
      <sub>Preset thumbnails — generated per source photo</sub>
    </td>
  </tr>
</table>

---

## Engineering highlights

**Rendering pipeline** — MetalPetal replaced an earlier Core Image / MTKView implementation when banding in 8-bit working space became visible on color-graded photos. `rgba16Float` working pixel format keeps gradients clean through the entire chain (output JPEG is 8-bit but every intermediate computes in fp16). Custom `CIColorKernel` shaders for shadows (gamma + luminance-mask blend), mirrored highlights, and luminance-masked white-lift. Continuous-draw `MTIImageView` with `cacheIntermediates: true` — slider drag at 120Hz.

**Slider responsiveness** — SwiftUI's default `@State` model re-evaluates the entire view body per drag tick; with 14 adjustments that budget is gone before the first render. Fix: extracted `AdjustmentSliderContainer` with local draft state, pushed `MTIImage` updates through `MTIRenderer` that bypasses SwiftUI. Parent state only mutates on Confirm.

**Adjustment math, tuned by ear** — exposure as `y = x · 2^EV` (linear multiply, ±1 stop cap), contrast as `y = 0.5 + (x − 0.5) · gain`. Brightness is the hard one: per-channel gamma desaturates colored pixels (lifts dim channels more than bright), luminance-gamma preserves saturation but clips strangely near white. Current implementation is per-channel gamma + a vibrance compensation pass + a luminance-masked white-lift kernel. Five tunable dials; iteration ongoing.

**Non-destructive editing** — originals preserved alongside displayed JPEGs; adjustments stored as a `Codable` struct in JSON. Re-editing loads original + re-applies. Picker, editor, save, paste, and preset thumbnails all funnel through one `MTIImageEditor` — single source of truth, so pasted edits match the editor preview exactly.

**Save quality + metadata** — JPEG quality 1.0 via `CGImageDestination` with `TIFF.Software = "Miraya"` and `EXIF.UserComment` injected. `PHAssetCreationRequest.addResource(.photo, data:)` instead of lossy `creationRequestForAsset(from:)`. Re-encoding skipped for unedited photos.

**Custom scroll + gesture infrastructure** — `ScrollOffsetObserver` (UIKit KVO on the parent `UIScrollView`'s contentOffset) drives the home page's shrinking header, feed's pull-to-refresh, and settings' hide-on-scroll. `LongPressDragGestureView` (UIKit gesture recognizers) for drag-reorder, coexists with `UIScrollView`'s pan that SwiftUI's `DragGesture` would block. CADisplayLink edge auto-scroll.

**Instagram integration** — real OAuth via Basic Display API, pull-to-refresh on the feed, disconnect with confirmation. Behind a feature flag.

---

## Design philosophy

Three words: **Calm. Expressive. Effortless.**

- *Calm*: soft sage greens, warm cream backgrounds. No neon, no drop shadows shouting for attention.
- *Expressive*: typography does the work — Abril Fatface for display, Jost for body. Sage is the brand primary across titles, FAB, selections.
- *Effortless*: one beautiful path for each task. No quality settings. No exposed filter graph.

Light-mode first; dark mode is "evening" (warm dark, not pure black). Three named themes: Golden Hour / Morning Light / Evening Studio.

---

## Status

In active solo development as of 2026. Remaining work: per-slider tuning, crop & rotate, share sheet, haptics, StoreKit subscription wiring.

---

## Tech stack

Swift 6, SwiftUI, MetalPetal, Core Image (bridged where needed), PhotoKit, Instagram Basic Display API. iOS 17+.

---

## Contact

Saif Mirza — saif.mirza@playonsports.com

Source code is private. Happy to walk through it in an interview.

# FIELD_TESTING.md — Phase 5

---

## 1. Using the debug panel

The **DEV** chip appears bottom-left in debug builds only. It is compiled from
`src/debug/`; the release variant compiles an empty stub from `src/release/`, so
the panel's code is not in the shipped APK at all — not stripped by R8, just
absent.

`DiagnosticsLog` also records nothing when `BuildConfig.DEBUG` is false. That's a
privacy property, not a size one: a log of what a student photographed is exactly
the kind of thing that undermines "nothing leaves your phone."

### The workflow it's built for

1. Photograph a page you know the number of.
2. Tap **DEV** → tap the scan row → type what it actually was: `p47 dim room tilted`.
   **Include the true page number.** Thirty seconds of typing now is the
   difference between a usable CSV and a pile of unlabelled rows.
3. Repeat 25–30 times across the conditions in §2.
4. **Export CSV** → open in a spreadsheet.
5. Sort by `fp_inliers`. Correct and wrong answers form two clusters. Put
   `minInliers` in the gap. Same for `ocr_score`.

That is the TUNING.md §2 procedure; the CSV turns it from an afternoon into
five minutes.

### Thresholds tab

Sliders change thresholds **live and unsaved**. Two experiments worth running:

- Set `cascade fingerprintFloor` to **0.0** → OCR never runs. Re-shoot your set.
  Compare to **1.0** → OCR always runs. The difference between those two CSVs is
  the honest answer to whether Phase 3 earns its ~1 MB and its second of latency.
- Push `minInliers` down until a wrong page appears. That number minus a margin
  is your ceiling.

Write whatever you settle on into `MatchingConfig` / `OcrMatchConfig` /
`CascadeConfig`. The sliders do not persist.

---

## 2. Edge cases to test on real phones

Ordered by how likely each is to actually bite you.

### Tier 1 — will definitely happen, test first

**Low-light classroom or evening study.** The single biggest cause of failure.
Fluorescent tubes also flicker at 50 Hz, which on a rolling shutter produces
banding that destroys ORB keypoints. Test under tube light specifically, not just
"dim".
→ Watch `keypoints` in the panel. Under ~80 the frame was unusable.

**Glare on glossy paper.** Textbooks printed on coated stock throw a specular
highlight that erases a whole region of the page. This is the failure mode the
dark camera UI and the torch toggle were designed around — verify the torch
actually helps rather than making it worse (it often makes it worse at close
range; if so, consider removing the control).

**Cheap phone cameras.** Fixed-focus or slow-autofocus modules on entry-level
devices. Test tap-to-focus works and that the capture isn't firing mid-hunt.

**Only part of the page in frame.** Students will not carefully frame a whole
page. Test half pages, corners cut off, thumb over the margin.

**Page curl near the spine.** ORB's homography assumes a plane. A page bowing
near the binding breaks that assumption on the inner third. Test a book held open
flat vs. one held naturally at 120°.

### Tier 2 — likely, and specific to your book

**Pages with near-identical layouts.** Exercise pages, tables of contents,
blank-lined worksheets, chapter dividers. These are where a *wrong* answer is
most likely, and where `minSeparation` earns its keep. Deliberately scan several
similar pages in a row and confirm you get "no match" rather than a confident
wrong page.

**Pages the fingerprint builder flagged as thin.** `build_fingerprints.py` prints
pages that produced very few features. Scan every one of them — they are your
known-weak set.

**Pages whose OCR snippets collided.** `PageTextIndex` logs pages with identical
reference text at load. Those can never be resolved by OCR.

**Torn, worn, written-on pages.** Second-hand textbooks have underlining,
highlighter, pen notes, folded corners, tea stains. Highlighter is worth special
attention: it changes local contrast dramatically and adds keypoints that exist
in the photo but not the index.

**Photocopied or reprinted editions.** If any student has a different printing
with different pagination, the app will be confidently wrong for them in a way no
threshold can fix. Worth asking about before rollout.

### Tier 3 — worth one pass each

- **Very old Android** (7.0 / API 24, your floor). CameraX behaves differently on
  legacy camera HAL devices.
- **2 GB RAM device under pressure** — several apps open, then scan repeatedly.
- **Scan 20 pages in a row** without leaving the app. Watch for slowdown or a
  crash: that is the memory question.
- **Rotate the phone / fold** — portrait is locked, but on 600dp+ screens
  targeting API 36 the lock is ignored (see PRELAUNCH.md).
- **Battery**: 30 consecutive scans, check battery drain and whether the phone
  gets hot. ORB plus camera preview is real CPU.
- **Airplane mode.** Everything should work identically. If anything breaks, you
  have an unintended network dependency.
- **A page that is not in the book** — your hand, a newspaper, a different
  textbook. Must always be "no match".

---

## 3. Performance review — what I found in the code

I audited the app rather than listing generic advice. Four real problems, all now
fixed:

### 3.1 Nothing ever released anything *(the serious one)*

`bookPdf.close()`, `pageOcr.close()` and `fingerprintIndex.release()` existed and
had **zero callers**. There was no `onTrimMemory`, no `onCleared`, no response to
memory pressure at all.

At rest the app held, in **native** memory the JVM heap profiler cannot see:

| | approx |
|---|---|
| ORB descriptor Mat | ~5 MB |
| Rendered page bitmap cache (3 pages) | ~19 MB |
| Open PdfRenderer + file descriptor | — |
| Tesseract Bengali model, once fired | tens of MB |

On a 2 GB device that makes PageFinder the obvious process for the system to
kill — which a student experiences as "it restarts and makes me wait every time".

**Fixed:** `PageFinderApplication.onTrimMemory` now calls
`AppContainer.releaseMemory()`. Bitmap cache drops on any pressure; Tesseract,
the PDF and the index release when backgrounded. Everything released is
reloadable. `ScanViewModel` re-prepares if it finds the container cold.

The container holds its `lazy` delegates explicitly so `releaseMemory()` can call
`isInitialized()` first — otherwise releasing would *create* the objects, and on
a cold start that means copying a 100 MB PDF out of assets in order to close it.

Cache also reduced from 3 pages to 2.

### 3.2 Main thread blocked on camera teardown

`onDispose { future.get().unbindAll() }` — `ListenableFuture.get()` blocks. If
the provider hadn't finished initialising, leaving the camera screen froze the UI
and could ANR. **Fixed:** the provider is captured when it resolves and unbound
by reference.

### 3.3 Native Mat leak on the exception path

`ImagePreprocessor.prepare()` released intermediates on success but its `finally`
only freed `rgba`. An exception in `resize()` or `clahe.apply()` leaked a native
Mat — invisible to a heap profiler, and a few of those is a crash on a small
device. **Fixed:** success flag plus full cleanup on every failure path.

### 3.4 R8 was disabled

Release builds shipped unminified. **Now enabled** with `isShrinkResources`, and
the JNI keep rules were already in place.

> **Test the minified release APK by hand before shipping.** OpenCV and Tesseract
> are reached through JNI, which R8 cannot trace. A missing keep rule fails at
> *runtime*, not build time. A green build proves nothing here — install the
> release APK and run a real scan.

### One thing I flagged and then decided against changing

I previously called the camera rebinding on every scan a "known issue". Having
thought it through properly, it is the right behaviour and I have documented it
in `CameraScreen` so nobody optimises it away later.

The situation: `AnimatedContent` removes `CameraScreen` during matching, the
binding disposes, and returning rebinds — a few hundred milliseconds per scan.
The obvious fix is to hoist the CameraX binding above the navigation so it
survives.

That trade is wrong here. Staying bound keeps the sensor and ISP powered for the
whole time a student sits reading a result, which is the majority of their time
in the app and is measured in tens of seconds. The rebind is a **bounded latency
cost paid once per scan, hidden behind a button tap and a 180 ms crossfade**.
Staying bound is a **continuous power cost**. On 2000 phones with small
batteries, prefer the bounded one.

If the CSV shows `total_ms` well under the wait students actually perceive, the
gap is this rebind — and the answer is still no.

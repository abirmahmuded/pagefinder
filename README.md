# PageFinder

Photograph a page of one printed textbook; the app tells you which page it is and
shows the note or video you attached to it.

Android, Kotlin, Jetpack Compose. **Fully offline** — the app declares no
`INTERNET` permission at all.

---

## How it works

```
camera capture
      │
      ▼
ORB fingerprint match ──── confident ────┐
      │                                  │
   not confident                         │
      ▼                                  │
Bengali OCR fallback ────────────────────┤
      │                                  │
   still not confident                   ▼
      ▼                        content lookup + PDF render
  "no match"                             │
                                         ▼
                                     result screen
```

Two matchers, one contract. Both return the same `PageMatchResult`, so the UI
never needs to know which answered.

The whole design is built around one rule: **"no match" is always better than a
wrong page.** Inlier thresholds, separation checks, and rejecting when the two
matchers disagree all exist to protect it. A student shown the wrong page twice
stops trusting the app permanently; a retry costs them two seconds.

---

## Documentation

Read in this order.

| Document | What it covers |
|---|---|
| **SETUP.md** | Creating the Studio project, version catalog, verified dependency versions |
| **CHECKLIST.md** | What data the app is waiting on from you |
| **CONTENT_GUIDE.md** | Adding a note or link to a page |
| **OCR_GUIDE.md** | Bengali OCR: downloads, reference-text format, measured findings |
| **TUNING.md** | Fixing matching accuracy, organised by symptom |
| **FIELD_TESTING.md** | The debug panel, edge cases, performance audit |
| **PRELAUNCH.md** | Play Store submission, deadlines, permissions, size |

## Offline tools (`tools/`)

Run on your computer, never on a phone.

| Script | Purpose |
|---|---|
| `build_fingerprints.py` | Builds `pages.dat` from the PDF. **Required.** |
| `extract_page_text.py` | Writes `page_text.json` from the PDF's text layer |
| `validate_content.py` | Catches typos in `page_content.json` before they ship |

---

## Source layout

```
app/src/main/java/com/nedgeinteractive/pagefinder/
├── camera/        permission handling, capture → upright bitmap
├── matching/      ORB engine, fingerprint index, cascade orchestration
├── ocr/           Tesseract, Bengali normalisation, fuzzy text matching
├── data/          content store, PDF rendering, page-number mapping
├── diagnostics/   scan records (no-op in release)
├── ui/            screens, theme, state machine
└── util/          asset installation

app/src/debug/     the tuning panel
app/src/release/   an empty stub of the same, so it cannot ship
```

---

## Things that will bite you if you forget them

**`--printed-offset`.** Printed page ≠ PDF index when a book has front matter.
Set it once when building `pages.dat`; everything downstream reads it back from
the database so the matcher and the viewer cannot disagree.

**Rebuild `pages.dat` after changing any ORB parameter.** The database header
stores them and the app asserts on load, so a mismatch fails loudly at startup
instead of quietly halving your match rate.

**Do not unify the two preprocessing pipelines.** `ImagePreprocessor` (CLAHE) and
`OcrPreprocessor` (denoise, no CLAHE) look similar and want opposite things.
CLAHE helps ORB and destroys Bengali OCR — measured, not assumed.

**Test the minified release APK by hand.** OpenCV and Tesseract are reached
through JNI, which R8 cannot trace. A missing keep rule fails at runtime, not
build time.

**Distribution rights for the textbook.** Bundling and shipping it is publishing
it. A copyright strike costs the developer account, not just the listing.

---

## Status

All five phases are built. What remains is data and field work, not code:

- [ ] Real PDF, `pages.dat`, `page_content.json`, `page_text.json`
- [ ] Thresholds calibrated against real photos (`FIELD_TESTING.md` §1)
- [ ] `values-bn/strings.xml` translated — the file is extracted and ready
- [ ] Decide whether the OCR fallback earns its place (`FIELD_TESTING.md` §1)
- [ ] Play closed testing: 12 testers, 14 continuous days — **start this first,
      it has the longest lead time of anything on the list**

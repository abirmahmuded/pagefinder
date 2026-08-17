# OCR_GUIDE.md — Phase 3, the Bengali fallback

---

## Before you build this: check whether you need it

The OCR fallback costs you ~1 MB of app size, a second or two of latency when it
fires, and a reference-text file you have to maintain alongside the book.

Run the Phase 1 bench on 30 real photos first. If fingerprint matching is already
at 95%+, the honest answer may be that this phase is not worth shipping. Keep the
code, set `CascadeStrategy.FINGERPRINT_ONLY`, and revisit if field data shows the
fallback would earn its keep.

I built it because you asked for it, and it works. But "it works" and "it is
worth its cost" are different questions.

---

## 1. Download `ben.traineddata`

Three variants exist. Measured sizes, fetched directly:

| Variant | Size | Use |
|---|---|---|
| **`tessdata_fast`** | **0.9 MB** | **Recommended.** What I tested with. |
| `tessdata` | 1.8 MB | Legacy + LSTM. No benefit here. |
| `tessdata_best` | 11.0 MB | More accurate, much slower. |

`fast` is only 0.9 MB — far smaller than the 15 MB+ I warned you about back in
Phase 0. At that size the accuracy-vs-size tradeoff barely exists; take `fast`
unless field testing proves you need more.

```bash
curl -L -o app/src/main/assets/tessdata/ben.traineddata \
  https://raw.githubusercontent.com/tesseract-ocr/tessdata_fast/main/ben.traineddata
```

Place it at exactly:

```
app/src/main/assets/tessdata/ben.traineddata
```

The `.traineddata` extension is already in `noCompress` (set in Phase 0), so it
sits uncompressed in the APK. `TesseractPageOcr` copies it to
`filesDir/tessdata/` on first use, because Tesseract needs a real filesystem path
and cannot read the APK asset stream.

**One non-obvious requirement:** the code initialises with `OEM_LSTM_ONLY`. That
is mandatory, not a preference — the legacy engine was removed from Indic
traineddata files, so the default OEM mode fails in a confusing way.

---

## 2. The reference text file — what I need from you

**Format: JSON, not CSV.** At `app/src/main/assets/page_text.json`:

```json
[
  { "page": 12, "text": "চতুর্থ অধ্যায় : আলোর প্রতিসরণ আলোর প্রতিসরণ একটি গুরুত্বপূর্ণ প্রাকৃতিক ঘটনা" },
  { "page": 13, "text": "সমকোণী ত্রিভুজের ক্ষেত্রে পিথাগোরাসের উপপাদ্য প্রযোজ্য হয়" }
]
```

You suggested CSV. I'd push back: Bengali sentences contain commas, CSV escaping
rules get applied inconsistently by whatever tool writes the file, and encoding
is implicit — a CSV saved as ANSI from Excel will silently destroy every Bengali
character. JSON is explicitly UTF-8, has no delimiter collision, and matches the
loader you already have from Phase 2. If you strongly prefer a spreadsheet
workflow, export TSV (tabs don't appear in prose) and I'll add a converter.

**Rules:**

- `page` — the number **printed in the book**. Same convention as everywhere else.
- `text` — the first line or two, **60–120 Bengali characters**. Below ~40 it
  cannot discriminate between pages; much above 120 and you are including text
  that falls outside the cropped region the OCR actually reads.
- Type it as it appears. Don't normalise, don't strip punctuation — the app does
  that on both sides.
- Pages you skip simply have no fallback. That's fine.

### You probably don't have to type it

If your PDF has a text layer, `tools/extract_page_text.py` writes the whole file:

```bash
python extract_page_text.py --pdf book.pdf --probe          # check first
python extract_page_text.py --pdf book.pdf \
    --out ../app/src/main/assets/page_text.json \
    --printed-offset -12
```

`--printed-offset` **must match** what you passed to `build_fingerprints.py`.

If the probe reports no text layer (scanned images), OCR the PDF **on your
computer** first — `ocrmypdf --language ben book.pdf out.pdf` — then run the
extractor against the output. Slow, one-off desktop work is exactly the kind you
don't want on a student's phone.

The extractor flags pages whose snippets come out **identical**. Those pages can
never be told apart by this method; extend them with `--chars` or edit by hand.

---

## 3. What I measured

I installed Tesseract 5.3.4 and the real Bengali model, rendered Bengali text
with proper conjunct shaping, applied simulated photo degradation (perspective
tilt, blur, uneven lighting gradient, sensor noise), and matched against a
200-page index.

### Finding 1 — do NOT reuse the Phase 1 preprocessing

You asked to reuse Phase 1's grayscale/contrast pipeline. **It destroys Bengali
OCR.**

| Preprocessing | Trigram similarity to ground truth |
|---|---|
| Raw grayscale | 0.38 |
| **CLAHE (Phase 1's pipeline)** | **~0.0 — pure garbage** |
| CLAHE + Otsu threshold | ~0.0 |
| Non-local-means denoise | **0.49 — best** |

The two pipelines want opposite things. ORB reads local intensity gradients, so
CLAHE sharpening them is exactly what helps it. Tesseract runs its own adaptive
binarisation first and is good at it — CLAHE hands it a frame where paper noise
has been amplified to the same amplitude as ink, and the binariser turns that
noise into thousands of blobs the layout analyser reads as characters.

Grayscale conversion is shared. Nothing else is. `OcrPreprocessor` and
`ImagePreprocessor` look similar and must not be merged.

### Finding 2 — denoise parameters

| Parameters | Top-1 | Mean score | Time (desktop, 1200×420) |
|---|---|---|---|
| h=7, template=7, search=21 (default) | 10/10 | 0.594 | 517 ms |
| **h=7, template=7, search=11** | **10/10** | **0.636** | **221 ms** |

Less than half the time, slightly better score. That's what's in the code.

### Finding 3 — page segmentation mode

PSM 6 (single uniform block) beat PSM 4 (variable columns): 0.49 vs 0.34. We
hand Tesseract a rectangular crop of body text, so there's no column structure
for PSM 4 to find — it just adds ways to get the layout wrong.

### Finding 4 — accuracy, and the number that matters

Final configuration, 200-page index, 10 simulated photos:

```
correct           10 / 10      correct page ranked #1 every time
wrong              0 / 10
mean score            0.64
mean separation       0.39
```

That looks great. **This is the number that matters more:**

```
best score achieved by an IMPOSTOR page:   0.34 – 0.46
weakest correct match:                     ~0.50
```

Pages from the same textbook share vocabulary, so a *wrong* page scores
surprisingly high. The usable gap is roughly 0.46 → 0.50. That is narrow.

Hence `minScore = 0.50`, which is stricter than it looks like it needs to be.
Loosening it to 0.40 would catch a few more true matches and start accepting
impostors.

**Caveat on all of the above:** my test text was generated from a ~40-word
vocabulary. A real textbook has thousands of distinct words, so real first lines
should be *more* distinctive and the real gap *wider*. Treat these thresholds as
a calibrated starting point, not a result. Recalibrate as in TUNING.md §2 — 25–30
real photos, plot correct-vs-impostor scores, set the threshold in the gap.

---

## 4. How the fallback is wired

`CascadingPageMatcher` is what the Phase 4 UI calls. It implements the same
`PageMatcher` interface, so the UI never needs to know which method answered —
`PageMatchResult.Match.source` tells it if it wants to phrase things differently.

**Default:** fingerprint runs; OCR runs **only** if fingerprint confidence is
below 0.55. Note that's higher than the fingerprint matcher's own acceptance
threshold of 0.35 — between 0.35 and 0.55 we'd rather spend a second on a second
opinion.

To change:

```kotlin
CascadingPageMatcher(
    fingerprint = pageMatcher,
    ocr = ocrMatcher,
    config = CascadeConfig(strategy = CascadeStrategy.ALWAYS_BOTH),
)
```

| Strategy | Behaviour |
|---|---|
| `FINGERPRINT_ONLY` | Phase 1 only. Useful for measuring what OCR actually adds. |
| `FINGERPRINT_THEN_OCR` | **Default.** OCR only on low confidence. |
| `ALWAYS_BOTH` | Both every time, combined. ~3× time-to-answer. |

### One decision worth understanding

**When the two matchers disagree, the cascade returns "no match".**

It does not pick the higher confidence. The two confidence values are computed
from completely different evidence — RANSAC inlier counts versus text similarity
— and are not comparable, however similar the shared 0–1 range makes them look.
If they disagree, at least one is wrong and there's no principled way to tell
which.

Asking the student to retake the photo costs them two seconds. Showing the wrong
page costs their trust in the app permanently.

---

## 5. Tuning the fallback

Everything is in `OcrMatchConfig` and `OcrConfig`.

| Symptom | Change |
|---|---|
| "Only N characters recognised" | Photo quality. Check `topCropFraction` — if students shoot at an angle the page top may be out of frame. Raise to 0.5. |
| Correct page found but rejected on score | Lower `minScore` **only after** confirming your impostor scores are low. Check the bench candidate table first. |
| Correct page rejected on separation | Two pages share wording. Extend their snippets in `page_text.json` — this is a data problem, not a threshold problem. |
| Wrong page returned | Raise `minScore` toward 0.60. Never trade this away. |
| Too slow | `denoise = false` (costs ~25% accuracy), or lower `longEdge` from 1600. |

The load-time warnings from `PageTextIndex` are worth reading — it flags snippets
that are too short and, importantly, groups of pages whose reference text is
identical. Those are unfixable by tuning and can only be repaired in the data.

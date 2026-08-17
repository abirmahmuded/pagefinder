# CHECKLIST.md — what's needed before real testing

The app is complete in structure. Nothing below is code work; it's the data the
code is waiting for.

---

## Blocking — the app will not run without these

### 1. The book PDF
```
app/src/main/assets/book/book.pdf
```
Under 100 MB. Confirm you have distribution rights before it reaches a student's
phone — see the note in `assets/book/README.md`.

**Also decide the delivery method now.** The current code copies the PDF out of
assets to `filesDir` on first launch, so a 100 MB book occupies ~200 MB on the
device. An install-time asset pack removes the duplicate entirely and keeps the
PDF out of your base module. `BookPdfLocator.resolve()` already takes the pack
path — this is a build-config change, not a code change.

### 2. The fingerprint database
```
app/src/main/assets/fingerprints/pages.dat
```
```bash
cd tools && pip install -r requirements.txt
python build_fingerprints.py --pdf ../app/src/main/assets/book/book.pdf \
    --out ../app/src/main/assets/fingerprints/pages.dat \
    --printed-offset -12 --selftest 12
```

**`--printed-offset` is the one number to get right.** Printed page = PDF index
+ 1 + offset. Front matter usually means a negative value. Everything downstream
— page display, notes, OCR snippets — keys off it. Get it wrong and every page
is silently off by a constant.

### 3. `ben.traineddata` — only if you're shipping the OCR fallback
```bash
curl -L -o app/src/main/assets/tessdata/ben.traineddata \
  https://raw.githubusercontent.com/tesseract-ocr/tessdata_fast/main/ben.traineddata
```
0.9 MB. Without it the app still works — the cascade degrades to fingerprint-only.

---

## Needed for the app to be useful (not to run)

### 4. Your notes and links
```
app/src/main/assets/page_content.json
```
Currently three sample entries pointing at fake YouTube URLs. Format and rules in
`CONTENT_GUIDE.md`. Validate before every build:
```bash
python tools/validate_content.py ../app/src/main/assets/page_content.json --db ...pages.dat
```

Without this the app identifies pages and shows the PDF, but the note card and
video button never appear — which is the actual reason the app exists.

### 5. OCR reference snippets — only if shipping the fallback
```
app/src/main/assets/page_text.json
```
Try the extractor first; if your PDF has a text layer you won't type anything:
```bash
python tools/extract_page_text.py --pdf book.pdf --probe
```

---

## Should happen before students see it

### 6. Bengali UI translation
```
app/src/main/res/values-bn/strings.xml
```
The file exists with every string extracted, but the values are still English.
A native speaker translates 34 strings; no code changes.

This is the highest value-per-effort item on the list. The app is for
Bangladeshi students reading a Bengali textbook, and an English-only interface is
a barrier for exactly the students most likely to need help finding a page.

### 7. Calibrate the thresholds against real photos
Currently set from my synthetic testing. `TUNING.md` §2 has the procedure: 25–30
photos of known pages in the conditions students actually use — dim room,
tilted, glossy paper under a tube light, half a page in frame — then set
`minInliers` in the gap between correct and wrong inlier counts.

**Do this before deciding whether to ship the OCR fallback at all.** Run with
`CascadeStrategy.FINGERPRINT_ONLY` first. If fingerprinting alone is at 95%+, the
fallback costs ~1 MB, a second of latency and a file to maintain for no gain.

### 8. Launcher icon
Still Android Studio's default green robot.

### 9. Test on a genuinely cheap phone
Not an emulator, and not your own phone. 2 GB RAM, an older Android version,
a mediocre camera. That device decides whether this works for most of your 2000
students, and it's where the memory ceiling and the ~200 MB install actually bite.

---

## Known gaps I deliberately did not build

- **No settings or about screen.** Nothing needed to go in one yet.
- **No scan history.** Would be genuinely useful — "the last 5 pages you looked
  up" — but it's a feature, not a gap in this phase.
- **Auto-capture.** You asked for a recommendation: manual, for the first
  version. Reasoning is in the `CameraScreen` doc comment. Short version: a
  reliable "page is steady in frame" signal means running the matcher on preview
  frames continuously, which is a battery complaint; the cheap proxies fire on
  any flat rectangle and would photograph desks.
- **Portrait only.** Locked in the manifest. Rotating a camera app mid-scan adds
  lifecycle complexity for no benefit here.

---

## First-run smoke test

1. Install on a real device. Grant camera access → viewfinder appears.
2. First launch shows "Opening the book" while the PDF copies. Capture is
   disabled until it finishes.
3. Photograph a page you know → correct page number, correct image.
4. Photograph pages 12, 45, 78 (or whichever have content) → note card and video
   button appear; the button opens YouTube.
5. Photograph something that isn't in the book — your hand, a wall → "Couldn't
   recognise this page" with a specific hint. **This is the most important test.**
   A wrong page here means the thresholds need work before anyone else uses it.
6. Pinch-zoom and pan the page image; double-tap toggles zoom.
7. Turn the system font size up to maximum in Android settings → nothing clips
   or overlaps.

Step 5 is the one to repeat most. Every threshold in this app was chosen so that
"no match" happens instead of a confident wrong answer, and that property is only
real if you verify it on your book.

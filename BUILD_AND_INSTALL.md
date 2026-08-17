# Building the APK and installing it on your phone

This project is now a complete, buildable Android project — including a
**real Chapter 1** wired in for testing: the actual PDF, a real ORB fingerprint
database built from it, real Bengali OCR data, and `page_content.json`
pointing each page at the right timestamp in your YouTube video.

I can't compile the APK myself (no Android build tools in my environment), but
GitHub can, for free, in about 3–5 minutes. Here's the whole path.

## 1. Create a GitHub repository

Go to github.com → New repository → name it `pagefinder` (private is fine) →
**do not** initialise it with a README (you already have one).

## 2. Push this project to it

Open a terminal in this project folder and run:

```bash
git init
git add .
git commit -m "PageFinder - Chapter 1 test build"
git branch -M main
git remote add origin https://github.com/<your-username>/pagefinder.git
git push -u origin main
```

(Replace `<your-username>` with your actual GitHub username. It'll ask you to
log in the first time — use a Personal Access Token as the password if it
asks, GitHub will prompt you through this.)

## 3. Let GitHub Actions build it

The push itself triggers the build automatically (there's a workflow file at
`.github/workflows/build-apk.yml` already set up for this). On your repo page:

1. Click the **Actions** tab.
2. You'll see a run in progress — click it, wait for the green checkmark
   (~3–5 minutes, mostly downloading OpenCV/Tesseract/CameraX the first time).
3. Scroll down to **Artifacts** → download **PageFinder-debug-apk**.
4. Unzip it — inside is `app-debug.apk`.

## 4. Install it on your phone

- Easiest: open the Actions artifact download link directly in your phone's
  browser (you'll need to be logged into GitHub in that browser), or
  AirDrop/USB/Google Drive the APK over from your computer.
- Tap the `.apk` file. Android will ask to allow installing from this source
  the first time — allow it.
- It installs as **PageFinder** (debug build, so you'll also see it can sit
  side-by-side with a future release build).

## 5. What to actually test

- Grant camera permission when asked.
- Point the camera at any of the 12 pages of Chapter 1 (আপনার বই বা প্রিন্ট করা
  পাতা, বা এমনকি স্ক্রিনে দেখানো পিডিএফ পাতাও কাজ করতে পারে) and tap to scan.
- A correct match shows the page number, the rendered PDF page, and — for
  pages 1–9 — a note plus a "watch on YouTube" link that jumps straight to
  the right timestamp.
- Photograph something **not** in the book (your hand, a wall) — it should
  say "no match," never guess wrong. This is the single most important test.
- Pages 10–12 (exercises) intentionally have no video link — that's expected,
  not a bug.

## Known limitations of this specific test build

- **Only Chapter 1 is bundled** (12 pages). Scanning a page from any other
  chapter will correctly return "no match."
- **OCR fallback thresholds are untuned** — they're using the defaults from
  the code, not calibrated against real photos of this book yet. This mainly
  affects edge cases (blur, glare, weird angles); mid-quality scans should
  still hit the ORB fingerprint match path directly, which was validated
  against machine-rendered pages.
- **`values-bn/strings.xml` is still the English template** — the UI itself
  will show English strings until that gets translated.
- This is a **debug build** — slightly larger and slower than a release
  build would be, and shows a "debug" badge. That's intentional for testing.

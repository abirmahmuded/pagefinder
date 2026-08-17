# PageFinder — Phase 0: project setup

Kotlin · Jetpack Compose · minSdk 24 · fully offline

---

## How to use this

I can't run Android Studio or a Gradle build, so this isn't a pre-synced
project — it's the part Studio *can't* generate for you. Studio generates the
Gradle wrapper, AGP/Kotlin plugin versions and the launcher icons correctly for
whatever version you have installed; guessing those for you would be the one
thing most likely to break your first sync.

So: create the project in Studio, then overlay these files.

### 1. Create the shell in Android Studio

`File → New → New Project → Empty Activity` (the Compose one)

| Field | Value |
|---|---|
| Name | `PageFinder` |
| Package name | `com.nedgeinteractive.pagefinder` |
| Language | Kotlin |
| Minimum SDK | API 24 |
| Build configuration language | Kotlin DSL + version catalog |

### 2. Overlay these files

Copy everything from this archive over the generated project, replacing:

- `settings.gradle.kts`
- `app/build.gradle.kts`
- `app/proguard-rules.pro`
- `app/src/main/AndroidManifest.xml`
- `app/src/main/res/values/strings.xml`, `themes.xml`
- the whole `app/src/main/java/com/nedgeinteractive/pagefinder/` tree
- `app/src/main/assets/`
- `.gitignore`

**Keep** Studio's `gradle/`, `gradlew`, `gradlew.bat`, `build.gradle.kts` (root),
`gradle.properties`, and `app/src/main/res/mipmap-*` and `drawable/`.

Delete the generated `ui/theme/*.kt` if Studio put them in a different package,
and delete its default `Greeting`/`GreetingPreview` composables.

### 3. Merge the version catalog

Open `gradle/libs.versions.toml` and add the entries from
`gradle-additions-libs.versions.toml`. **Add, don't replace** — Studio's file
already pins `agp` and `kotlin` to versions matching your installed toolchain.

One thing to check: the additions reference `version.ref = "lifecycleRuntimeKtx"`
for `lifecycle-runtime-compose`. That's the name Studio normally generates. If
yours is named differently, point it at whichever ref your catalog uses.

### 4. Sync and run on a real device

You should see the scaffolding screen reporting **OpenCV native library: loaded**
and the camera permission state. That's the smoke test — it proves the OpenCV
`.so` files loaded for that device's ABI, which is the single thing most likely
to be silently broken.

---

## Versions

These are the ones I verified against upstream sources (Aug 2026):

| Dependency | Version | Notes |
|---|---|---|
| CameraX | 1.6.1 | Stable. 1.6.x moved to the CameraPipe backend. If you hit device-specific oddities, 1.5.3 is the previous line. |
| OpenCV | 4.12.0 | `org.opencv:opencv` on Maven Central. 4.13.0 also exists. **Stay on 4.x** — 5.x is published but is a major release with API breaks, and every ORB tutorial you'll find targets 4.x. |
| Tesseract4Android | 4.9.0 | JitPack only, not Maven Central. Bundles Tesseract 5.5.1. |
| Compose BOM | 2026.06.01 | Keep Studio's if it generated something newer. |
| compileSdk / targetSdk | 36 | Bump to 37 if it's stable when you read this and Play requires it. |

**Caveat:** I couldn't execute a Gradle sync from where I'm working, so I can't
tell you these resolved — only that each coordinate is real and each version is
published. Your first sync is the actual verification. If OpenCV fails to
resolve, check `central.sonatype.com/artifact/org.opencv/opencv` for the current
4.x; if Tesseract4Android fails, the JitPack repo in `settings.gradle.kts` is the
first thing to check.

---

## What got created

```
app/src/main/java/com/nedgeinteractive/pagefinder/
├── PageFinderApplication.kt     app entry; loads OpenCV once at startup
├── AppContainer.kt              manual DI container (no Hilt — see the file)
├── MainActivity.kt              single activity, Compose host
│
├── camera/
│   └── CameraPermission.kt      ✅ working runtime permission scaffolding
│
├── matching/                    ← Phase 1
│   ├── OpenCvRuntime.kt         ✅ working native library loader
│   ├── PageMatcher.kt           interface + PageMatchResult sealed type
│   └── FingerprintIndex.kt      interface + the key architectural note
│
├── ocr/                         ← Phase 3
│   └── PageOcr.kt               interface + Bengali/Tesseract gotchas
│
├── data/                        ← Phase 2
│   ├── PageContent.kt           PageContent / PageLink / LinkKind
│   ├── PageContentRepository.kt interface + content-update strategy note
│   └── BookPdfSource.kt         interface + PdfRenderer constraints
│
├── ui/                          ← Phase 4
│   ├── PageFinderRoot.kt        temporary smoke-test screen
│   └── theme/                   Color.kt, Type.kt, Theme.kt
│
└── util/
    └── AssetInstaller.kt        ✅ working; atomic asset → filesDir copy

app/src/main/assets/
├── book/          book.pdf goes here (gitignored)
├── fingerprints/  precomputed ORB index (Phase 1)
└── tessdata/      ben.traineddata (Phase 3)
```

✅ = real working code. Everything else is an interface with the design
constraints documented in KDoc, so Phase 1 has something to implement against.

---

## Four things worth deciding before Phase 1

**1. The fingerprint index is built offline, not on-device.**
This is the biggest call in the whole project and it's baked into the
scaffolding. You need a small desktop tool (Python + `opencv-python` is easiest)
that renders each PDF page, extracts ORB descriptors, and writes a binary index
into `assets/fingerprints/`. Extracting features from a few hundred pages at
first launch would take minutes on a cheap phone, get killed by the system, and
produce an identical artefact on all 2000 devices. Build it once.

**2. App size is your real constraint, not compute.**
The OpenCV AAR alone is ~112 MB because it carries native libs for four ABIs.
Add a ~100 MB PDF and Tesseract. The App Bundle splits native libs per-ABI so
each student downloads roughly one quarter of that, but you'll still be near
Play's base-module ceiling. Check the current limit before you commit — if
you're over, move the PDF into an **install-time asset pack**, which is designed
for exactly this and doesn't count against the base module the same way.

**3. Confidence thresholds matter more than accuracy.**
A student shown the wrong page twice stops trusting the app permanently.
`PageMatchResult` therefore carries a confidence and a runner-up, so Phase 1 can
say "not sure, try again" instead of guessing. Decide the threshold empirically
in Phase 5 against real photos taken in bad light at bad angles — not against
clean PDF renders.

**4. Content updates.**
Bundling links in assets means every new YouTube link is an app release that
most of 2000 students won't install. The note in `PageContentRepository.kt` lays
out the options. Worth choosing now, because it's cheap today and a migration
later.

---

## One legal check

You're bundling a textbook PDF and distributing it. That's publishing it.
Make sure you have the right to — publisher permission, an open-licence edition,
or a freely-distributable government textbook. A Play copyright complaint costs
you the developer account strike, which is far more expensive than the takedown.

# PRELAUNCH.md — Play Store submission

Checked against Play policy as of **11 August 2026**. Dates below are close;
verify in Play Console rather than trusting this file.

---

## Time-critical — read this first

### Closed testing: 12 testers, 14 continuous days
If your Play developer account is a **new personal account**, Google requires a
closed test with at least 12 testers running continuously for 14 days before you
can apply for production access.

**This has a two-week minimum lead time and it cannot be compressed.** If you
plan to launch to 2000 students on a date, work backwards from it now. Recruit 12
students, get them opted in, and start the clock — everything else on this list
can happen during those 14 days.

### Target API 36 — deadline 31 August 2026
From that date, new apps and updates must target Android 16 (API 36).
**You are already compliant** — `targetSdk = 36` was set in Phase 0. Nothing to do,
but do not downgrade it.

One consequence worth knowing: apps targeting API 36 **cannot lock orientation on
screens 600dp and wider**. Your manifest sets `screenOrientation="portrait"`; on
phones it still applies, on tablets and foldables it is ignored. The app won't be
rejected, but it must not *break* in landscape on a large screen. Test on a
tablet or a foldable emulator.

### Developer verification / package registration — 30 September 2026
Play apps must have their package name registered in Play Console. Most existing
apps were auto-registered in March 2026, but a **new** app needs checking.
Unregistered apps face removal. Check Play Console → Home → developer
verification. Requires government ID; submitting an altered document can cost you
the account.

Enforcement starts in Brazil, Indonesia, Singapore and Thailand, with global
rollout in 2027 — Bangladesh isn't in the first wave, but registration is a Play
Console requirement regardless of where your users are.

---

## Permissions and Data Safety

### What the app declares
```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-feature android:name="android.hardware.camera.any" android:required="true" />
```
That's the whole list. **No `INTERNET` permission** — verify this survived to
your final manifest by checking the merged manifest in Android Studio
(Build → Analyze APK → AndroidManifest.xml). Libraries can add permissions
through manifest merging without you noticing.

### Data Safety form
This is the easiest one you will ever fill in, and worth getting exactly right
because it's a genuine selling point:

- **Data collected:** None.
- **Data shared:** None.
- **Data encrypted in transit:** N/A — no data leaves the device.
- **Can users request deletion:** N/A — nothing is stored off-device.

Camera access without collection is *not* data collection under Play's
definition, as long as images are never transmitted or persisted. Yours are held
in memory and recycled.

Confirm before submitting: `DiagnosticsLog` records nothing in release builds,
and the debug panel is compiled out entirely via the release source set.

### Prominent disclosure
Not required, since you don't collect or transmit anything. The permission screen
already explains the use in-context, which is what Play asks for.

### Photo and Video Permissions policy
Doesn't apply — you use `CAMERA` for live capture, not `READ_MEDIA_IMAGES` to
access the gallery. Make sure no leftover gallery-picker code from the Phase 1/2
benches survives; those screens were deleted, but check the merged manifest for
media permissions.

---

## App size

Run **Build → Analyze APK** on the release AAB and check:

- [ ] Base module download size. The 100 MB PDF plus OpenCV's native libs put you
      near Play's ceiling. If over, move the PDF to an **install-time asset pack**
      — `BookPdfLocator.resolve()` already accepts the pack path.
- [ ] Confirm the AAB splits native libs per ABI, so a student downloads roughly
      one quarter of OpenCV rather than all four architectures.
- [ ] Check the **installed** size, not just the download. If you're still using
      the copy-from-assets path, the PDF exists twice on device — ~200 MB for a
      100 MB book. On a 16 GB phone that's a real uninstall driver, and it's the
      strongest argument for the asset pack.
- [ ] Confirm `ben.traineddata` (0.9 MB) is present if you're shipping OCR, and
      **absent** if you decided not to.

---

## Build and release

- [ ] `isMinifyEnabled = true` — now on. **Install the minified release APK and
      run a real scan.** OpenCV and Tesseract go through JNI; a missing keep rule
      fails at runtime, not build time.
- [ ] Launcher icon — still the default Android robot.
- [ ] `versionCode` / `versionName` set deliberately.
- [ ] Upload key generated and **backed up somewhere you won't lose it**. Losing
      it means you cannot update the app.
- [ ] Enable Play App Signing.
- [ ] Remove `android:largeHeap="true"` if the memory work made it unnecessary —
      measure with the Memory Profiler rather than guessing.

---

## Store listing

- [ ] Content rating questionnaire — unrated apps are not allowed. An education
      utility with no user content, ads or purchases rates as Everyone.
- [ ] Privacy policy URL. Required whenever the app requests a sensitive
      permission, and camera counts. Yours can be four sentences; host it on
      nedgeinteractiveai.com.
- [ ] Screenshots. Use the real app on a real page — the result screen with a
      note and video button is the clearest demonstration of what it does.
- [ ] Short description in **Bengali** as well as English, if your listing targets
      Bangladesh.
- [ ] Category: Education.
- [ ] Ads declaration: No.

---

## The copyright question

You are bundling and distributing a textbook. That is publishing it. Before this
reaches 2000 devices, be certain you have the right — publisher permission, an
open-licence edition, or a freely distributable government textbook (NCTB books
generally qualify).

A copyright complaint doesn't just take the app down; it puts a strike on your
developer account, which is the expensive part and the harder one to undo.

---

## Final sanity pass

- [ ] Airplane mode: everything works identically.
- [ ] Fresh install on a wiped low-end device: first-run copy completes, and the
      wait is explained rather than looking frozen.
- [ ] Scan something not in the book → "no match", never a wrong page. **Repeat
      this one most.** Every threshold in the app exists to make it true, and it
      is only true once you've verified it on your book.
- [ ] System font size at maximum: nothing clips.
- [ ] `values-bn/strings.xml` actually translated, not still the English template.

# TUNING.md — what to change when matching misbehaves

Every number here lives in `MatchingConfig` (`matching/OrbParams.kt`) except
where noted. Change one thing at a time and re-run the bench.

---

## First, read the failure correctly

The bench prints a candidate table. **Look at it before changing anything** —
the two failure modes need opposite fixes and they are easy to confuse.

| What the table shows | What's actually broken |
|---|---|
| Correct page **is** in the list, but inliers below `minInliers` | Acceptance is too strict → §2 |
| Correct page **is** in the list but not first | Verification is weak → §2 |
| Correct page **is not in the list at all** | Coarse search is losing it → §1 |
| A wrong page has high inliers | False positives → §3 |
| Very few query keypoints | Capture/preprocessing → §4 |

That distinction matters. Raising `minInliers` will never fix a coarse-stage
miss, and loosening the coarse ratio will never fix a false positive.

---

## §1 Correct page never reaches the candidate list

The coarse vote is dropping it. In order of what to try:

1. **`candidateCount` 10 → 15.** Nearly free — verification is ~360k
   comparisons per candidate against ~20M for the coarse pass.
2. **`coarseQueryFeatures` 400 → 600.** More query descriptors voting.
3. **`COARSE_PER_PAGE` in the Python script, 250 → 400.** More of each page's
   descriptors are searchable. **Requires rebuilding `pages.dat`.** This is the
   strongest lever and also the most expensive — coarse cost scales linearly
   with it.
4. **`coarseRatio` 0.90 → 0.95** and **`coarseMaxDistance` 80 → 96.** Lets
   weaker evidence vote. Cheap, slightly noisier candidate list.

I measured this during development: at `COARSE_PER_PAGE=100` the correct page
was missing from the top 5 in roughly a third of tests; at 250 it reached the
top 10 every time. If you are seeing coarse misses, this is where they are.

---

## §2 Correct page found but rejected

**`minInliers` is the single most important number in the app.** Default 15 is
a starting point, not a result.

Calibrate it properly. Take 25–30 photos of pages you know, in the conditions
students will really use — dim room, tilted, glossy paper under a tube light,
half the page in frame — and record two columns from the bench:

- inlier count when the top candidate is **correct**
- inlier count when the top candidate is **wrong**

Plot them. Set `minInliers` in the gap. If there is no gap, the problem is
upstream (§1 or §4), not here — do not paper over it by lowering the threshold.

Other levers:

- **`minSeparation` 0.35 → 0.25** if legitimate matches are being killed by a
  close runner-up. Common in books with repeated layouts (exercise pages,
  tables) where two pages genuinely share structure.
- **`refineRatio` 0.75 → 0.80** yields more candidate correspondences for
  RANSAC. Loosen this before lowering `minInliers` — RANSAC filters the extra
  noise, so it costs you less accuracy.
- **`strongInliers` 45** only rescales the confidence number. It does not change
  which page wins. Set it near the median inlier count of your correct matches
  so confidence reads sensibly.

---

## §3 Confidently wrong answers

Treat these as the serious bug. A student shown the wrong page twice stops
trusting the app permanently, and a rejection costs them one retry.

1. **Raise `minInliers` first.** Blunt but effective.
2. **Raise `minSeparation` 0.35 → 0.50.** Most false positives have a
   runner-up close behind; genuine matches usually run far ahead.
3. **Tighten `refineRatio` 0.75 → 0.70.** Fewer, higher-quality correspondences.
4. **Tighten `ransacReprojThreshold` 5.0 → 3.0.** Demands better geometric
   consistency. Push too far and legitimate matches on curled pages start
   failing.

The homography plausibility check (`isPlausibleHomography`) already discards
matches whose geometry folds or collapses, which removes a large class of these
before they reach scoring. If the bench shows `(degenerate H)` next to a
candidate, that check did its job.

---

## §4 Very few query keypoints (`minQueryKeypoints`, default 80)

This is a capture problem, not a matching problem. Check in this order:

- **Is the page filling the frame?** ORB needs the text at roughly the scale it
  was indexed at. A page shot from a metre away has almost no usable detail
  after downscaling to 1500 px.
- **Motion blur.** The most common cause by far. In Phase 4, gate capture on
  CameraX's focus state rather than firing on the shutter press.
- **`FAST_THRESHOLD` 20 → 12** finds more (weaker) corners. **Requires
  rebuilding `pages.dat`** — it is an `OrbParams` value, and the index asserts
  that both sides match.
- **`WORK_LONG_EDGE` 1500 → 2000** gives more detail on dense Bengali text, at
  roughly 1.8× the extraction cost and database size. Also a rebuild.

---

## Speed

Measured split on the bench: extraction, coarse vote, verification.

- Extraction dominant → lower `WORK_LONG_EDGE` or `NFEATURES` (rebuild).
- Coarse dominant → lower `COARSE_PER_PAGE` (rebuild) or `coarseQueryFeatures`.
- Verification dominant → lower `candidateCount`.

Do not micro-optimise before you have accuracy. It is much easier to speed up a
correct matcher than to fix a fast wrong one.

---

## Anything marked "requires rebuilding pages.dat"

Change the value in **both** `tools/build_fingerprints.py` and `OrbParams.kt`,
then re-run the script. The database header stores every ORB parameter and
`AssetFingerprintIndex.load()` asserts them, so a mismatch throws at startup
with a message naming the offending parameter — rather than quietly halving your
match rate, which is what would otherwise happen.

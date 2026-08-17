# CONTENT_GUIDE.md — adding a note or link to a page

Everything a student sees beyond the page image itself lives in **one file**:

```
app/src/main/assets/page_content.json
```

---

## The format

A JSON array. One object per page **that has something attached**. Pages with
nothing attached simply do not appear — that is the normal case, not an omission
you need to fix.

```json
[
  { "page": 12, "note": "Remember: this formula only applies to right triangles", "link": null },
  { "page": 45, "note": null, "link": "https://youtube.com/watch?v=example" },
  { "page": 78, "note": "See also page 80", "link": "https://youtube.com/watch?v=example2" }
]
```

| Field | Type | Rules |
|---|---|---|
| `page` | number | **The number printed in the book**, not a PDF index. No quotes. |
| `note` | string or `null` | Shown as text above the page image. Keep it under ~400 characters — it shares a phone screen with a full page scan. |
| `link` | string or `null` | Must start with `http://` or `https://`, or it will not open. |

At least one of `note` / `link` must be filled in. An entry with both null does
nothing.

---

## Adding a new entry — the whole process

1. Open `app/src/main/assets/page_content.json`.
2. Add an object to the array. **Comma after every entry except the last one.**
3. Validate:
   ```bash
   cd tools
   python validate_content.py ../app/src/main/assets/page_content.json \
                              --db ../app/src/main/assets/fingerprints/pages.dat
   ```
4. Rebuild and reinstall the app.
5. Check it in the Phase 2 bench: type the page number, press Show.

**Do not skip step 3.** A wrong page number is completely silent — the app will
not crash, it will just never show that note, and you will only find out if a
student happens to mention it. The validator catches duplicate pages, page
numbers as strings, missing URL schemes, and page numbers that do not exist in
the book. It takes two seconds. Make it part of your release checklist.

---

## The rebuild requirement

`page_content.json` is bundled inside the app. **Every content change means a
new release that all ~2000 students must install.**

Be honest with yourself about what that means in practice: a meaningful share of
students will never update. Batch your content edits and ship them alongside
changes they actually want, rather than pushing a release for a single new
YouTube link.

---

## Common mistakes

**Trailing comma after the last entry.** By far the most frequent. JSON does not
allow it. This is what the validator catches first.

```json
{ "page": 78, "note": "last one", "link": null },   ← remove this comma
]
```

**Quoting the page number.** `"page": "45"` is a string, not a number, and will
not match anything.

**`"note": null` versus `"note": ""`.** Both work, but prefer `null` — it reads
as "nothing here" rather than "an empty thing".

**Assuming the PDF page number.** If your book has front matter, printed page 45
is not PDF page 45. The app handles that conversion from the mapping recorded
when you built `pages.dat`, so always use the number a student would read off
the paper. If the bench shows a page that is consistently off by a fixed amount,
your `--printed-offset` was wrong when you built the fingerprint database — fix
it there and rebuild, do not compensate in this file.

**Apostrophes and quotes inside a note.** Escape double quotes as `\"`. Or use
typographic quotes (`"` `"`), which need no escaping and look better anyway.

---

## Future option: updating content without a rebuild

*Not built — noted so the decision stays open.*

The same JSON could be hosted as a static file (GitHub Pages, Cloudflare Pages,
any object storage — free at this traffic) and fetched on app start, cached to
`filesDir`, with the bundled copy as the fallback when there is no network.

That would let you add a video link and have every student see it the next time
they open the app with data connected — no release, no reinstall.

What it costs: the `INTERNET` permission, which the app currently does not
declare at all. That absence is presently a hard guarantee — no student's data
or camera image can leave the device, which makes the privacy story trivially
simple and the Play Data Safety form nearly empty. Adding network access to
fetch a small text file is defensible, but it is a genuine change in what you
are promising, and worth deciding deliberately rather than drifting into.

A middle path that keeps the guarantee: let a student **import** an updated
content file through the share sheet or a file picker. Fully offline, and you
can distribute the file through whatever channel already reaches these students.
Less convenient, no permission, no promise broken.

---

## Where this fits in the code

| File | Role |
|---|---|
| `data/PageContent.kt` | one entry, as a Kotlin data class |
| `data/PageContentRepository.kt` | parses the JSON once at startup into a `Map<Int, PageContent>` |
| `data/PageResult.kt` | combines page image + note + link into what the UI shows |
| `tools/validate_content.py` | the pre-flight check |

Lookups are a hash-map hit, so `contentFor(page)` is not a suspend function and
costs nothing to call during composition.

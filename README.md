# jens-thoemmes.com

Academic portfolio of Jens Thoemmes, CNRS research director (UTOPI, UMR 5311). Static site
served by GitHub Pages from the repository root.

## Structure

| Path | Contents |
| --- | --- |
| `index.html` | The entire site. Markup, CSS, publication data and logic in one file. |
| `assets/fulltext/` | Self-hosted open-access PDFs, one per publication, named by HAL id. |
| `assets/` | Social card image: `social-card.svg` is the source, `social-card.png` is what the meta tags reference. |
| `favicon.svg`, `favicon.png`, `apple-touch-icon.png` | Site icon. The PNGs are rendered from the SVG. |
| `sitemap.xml` | The page plus every full-text PDF. No `#fragment` URLs: crawlers strip them. |
| `robots.txt`, `CNAME` | Crawler rules, custom domain. |
| `tools/render-static.js` | Regenerates the static copy of the publication list, the pages under `p/` and their sitemap block. See below. |
| `p/<slug>/index.html` | One page per publication. Generated, never edited by hand. |
| `tools/author-names.json` | Full author names per entry, for the `citation_author` tags. |

## After changing publicationsData, run this

```sh
node tools/render-static.js
```

The list is drawn by `renderPublications()` at runtime, so a crawler that does not execute
JavaScript would otherwise see a page with no publications on it. Google Search renders JS;
Google Scholar's crawler and most AI fetchers do not. This script writes the same cards into
`#publicationsList` as plain HTML, between two markers. On load the runtime replaces them with
identical output, so a human visitor sees no difference.

Skipping it fails silently: the page looks perfect in a browser while every crawler reads a
stale list. The script needs no network and calls no external API, so unlike a HAL sync script
it cannot break when someone else's service changes.

Publication records live in the `publicationsData` object inside `index.html`, grouped into
`books`, `bookChapters`, `journalArticles`, `conferencePapers`, `technicalReports` and
`preprints`. Counts shown on the page are computed at runtime from that object, so the
static numbers in the markup and meta tags are only fallbacks for crawlers.

Fields used per entry:

- `url`: the HAL record. The archive of record.
- `fullText`: local path under `assets/fulltext/`. Renders the "Full text (PDF)" button, second in
  the row, or first and highlighted when the entry has no published version to link to.
- `url`, when it is not a HAL address: the button is labelled by target ("View on SSRN",
  "View PDF", otherwise "Publisher's page"). See `recordLabel()`.
- `doi`: bare DOI. Renders the "Published version" button, first in the row and highlighted,
  linking to `https://doi.org/<doi>`, and is exported in BibTeX. The CNRS browser extension
  Click & Read finds publications by their DOI, so an entry without one gets no button from it. It reads the DOI from the link
  address, or from the `data-doi` attribute that `doiAttribute()` adds where the address has none.
- `doiOpensText: true`: the DOI opens the work itself, with its text in open access. Only then is it
  written out in the line under the authors, with a green "Read" button (`doiHtml()`). Leave it
  unset for a paywall, a whole volume, an issue page or a broken target.
- `publishedUrl`: address of the published version when there is no DOI or the DOI is broken.
  Takes precedence over `doi` for the button only. See `publishedLink()`.
- `publisherPage`: catalogue or sales page of the book, where the text cannot be read. Renders a
  secondary "Publisher's page" button after the PDF, so that a shop page never comes first.
- `fullTextPages`: `"published"` when the self-hosted PDF carries the page numbers of the
  published version, `"differ"` when it is an author manuscript with its own numbering. The
  card then says so under the buttons, because a reader quoting a page needs to know. Leave it
  unset when the entry has no page range to compare against (online journals, most books).
  HAL's own declaration of the file type is not a substitute: `halshs-05091388` is declared a
  publisher file and is a manuscript. Check the printed numbers in the PDF.
- `doiResolves: false`: suppresses the button for a DOI that is registered but whose publisher
  target is broken. The DOI stays in the BibTeX export. `publishedUrl` can supply a working link.

## One page per publication

`tools/render-static.js` also writes `p/<slug>/index.html` for every entry, where the slug is
the HAL id (or `book-1`, `pre-1` for the two entries without one). Each page carries the
abstract, the links, the reference, the BibTeX entry, an RIS download and the `citation_*` meta
tags that Google Scholar reads, including `citation_pdf_url` for the self-hosted PDF. Card
titles on the main page link to these pages. The script deletes and rebuilds `p/` on every
run and rewrites the block of `sitemap.xml` between its two markers.

`citation_author` wants full names. They are in `tools/author-names.json`, taken from HAL and
kept only where they match the entry's author string; an entry missing there falls back to
initials. Add the names there when adding a publication.

## Citing

Every card carries a "Cite" block: the full reference as plain text, a button that copies it,
a button that copies the BibTeX entry and a button that downloads an RIS file. The block is a
`<details>` element, so the reference can be opened and selected without JavaScript.

The reference, the BibTeX entry and the RIS record are built from the entry's fields by
`formatReference()`, `bibtexEntry()` and `risEntry()`, which sit between `publicationsData`
and the `// Combine all publications` line. `tools/render-static.js` evaluates that stretch of
the script, so the static cards and the runtime cards cannot differ. Keep `volume` in the form
`17(2)`, `(22)` or `1`, and `authors` in the form `Surname, I., & Surname, I.`: the exporters
parse both.

## After editing the social card or the icon

```sh
rsvg-convert -w 1200 -h 630 assets/social-card.svg -o assets/social-card.png
rsvg-convert -w 32 -h 32 favicon.svg -o favicon.png
rsvg-convert -w 180 -h 180 favicon.svg -o apple-touch-icon.png
```

LinkedIn, Facebook and X do not render SVG preview images, which is why the PNG exists.

Abstracts are in `publicationAbstracts`, keyed by entry id, as `[language, text]`. They are the
abstracts deposited on HAL (`<lang>_abstract_s` in the API), in the language of the publication
when HAL has one. The card shows them in a collapsed block and the search box matches them.

## Linkable views

Filters and the interface language are written to the query string, so a view can be shared:
`?theme=Remote+Work`, `?type=book`, `?year=2024`, `?lang=de` (language of the publication),
`?q=Reynaud`, `?hl=fr` (language of the interface). `applyUrlState()` reads them on load.

Interface text is in the `translations` object (`en`, `fr`, `de`). Every user-visible string
belongs there, not in the markup, except the fallback copy that ships in the HTML for crawlers
and for readers without JavaScript.

## Why the PDFs are self-hosted

HAL runs Anubis, a proof-of-work anti-scraper gate, on every `hal.science` and
`shs.hal.science` URL: landing pages, `/document` and direct `/file/*.pdf` alike. The trigger is
the User-Agent, so any real browser is shown a "Making sure you're not a bot!" screen before the
file, and no URL form or request header avoids it. HAL's `robots.txt` separately blocks
`facebookexternalhit`, `ClaudeBot`, `GPTBot`, `PerplexityBot`, `Applebot` and others outright,
so link previews and AI assistants cannot reach the full texts at all.

Serving the PDFs from this domain removes both problems. HAL stays linked on every card as the
archive of record.

The same gate now runs at OpenEdition and Érudit, and Cairn and MDPI have their own bot walls.
So do not assume a publisher link is a working route to a PDF.

## Updating from HAL

Roughly three or four publications a year, so this is a manual pass, not a pipeline. There is
deliberately no script: at this frequency one would rot between runs faster than it would save
effort.

1. **List what HAL has.** The API needs no key:

   ```
   https://api.archives-ouvertes.fr/search/?q=authFullName_s:"Jens Thoemmes"
     &fl=halId_s,title_s,producedDateY_i,docType_s,fileMain_s,doiId_s,journalTitle_s
     &rows=500&wt=json
   ```

2. **Diff against the site.** Compare `halId_s` against the ids already in the `url` fields of
   `index.html`. Watch for duplicate HAL records of the same text: `hal-03095608` and
   `hal-01573501` are the same chapter, and only one is still returned by the API.

3. **Full text.** `fileMain_s` gives the PDF. Download it with **no User-Agent header**, which is
   what gets past the gate:

   ```
   curl -H "User-Agent:" -o assets/fulltext/<halId>.pdf https://hal.science/<halId>/document
   ```

   Then check it is a real file, not a saved challenge page: it must start with `%PDF-`, contain
   `%%EOF`, and match HAL's `content-length`.

4. **DOI.** Take it from `doiId_s`. When HAL has none, Crossref can be searched by title, but
   verify each hit by hand. One in twelve of those matches was wrong here: the PUF book
   *Vers la fin du temps de travail?* matched a DOI belonging to Claude Durand's review of it,
   because JSTOR lists reviewer and reviewed author together.

5. **Verify, do not trust.** A metadata field is a hypothesis. OpenAlex advertised publisher PDF
   URLs for thirteen items; when actually fetched, only three returned a PDF. Check the DOI
   resolves and, if it does not, work out whether the cause is a bot wall (fine for human
   visitors, leave it alone) or a dead target (set `doiResolves: false`).

6. **Abstract and page numbers.** Add the HAL abstract to `publicationAbstracts`, and set
   `fullTextPages` after looking at the PDF.

7. **Then update:** add the entry, add the sitemap line for the new PDF, and refresh
   `dateModified` in the JSON-LD blocks and `lastmod` in `sitemap.xml`. The visible counts need
   no edit, but the fallback numbers in the meta tags and static markup do.

## Checking the mirror is current

Local copies go stale silently if a HAL deposit is revised. Compare byte sizes:

```sh
for f in assets/fulltext/*.pdf; do
  id=$(basename "$f" .pdf)
  # -L matters: halshs-* ids redirect from hal.science to shs.hal.science
  remote=$(curl -sIL -H "User-Agent:" "https://hal.science/$id/document" \
           | awk 'tolower($1)=="content-length:"{print $2}' | tr -d '\r' | tail -1)
  local=$(wc -c < "$f" | tr -d ' ')
  [ -n "$remote" ] || { echo "NO FILE ON HAL  $id"; continue; }
  [ "$remote" = "$local" ] || echo "STALE $id  local=$local remote=$remote"
done
```

A size difference alone does not mean the file changed. HAL rebuilds its cover page from the
current record, and the PDF bytes drift by a few bytes even when no text changes: on 2026-11-24,
68 of 78 files were flagged and only 4 differed in text, all on the cover page (a corrected
title or author name). For each flagged file, download it and compare the text:

```sh
diff <(pdftotext assets/fulltext/<id>.pdf -) <(pdftotext <downloaded>.pdf -)
```

Replace the local copy only when the text differs.

One file is deliberately not a byte copy of its HAL deposit: `hal-00933541.pdf` (Travail et
Emploi, 1995). The deposit is an 8.1 MB scan at 600 dpi with no text layer, and Google Scholar
indexes neither image-only PDFs nor files above 5 MB. The local copy keeps the HAL cover page,
reduces the 18 scanned pages to 300 dpi and adds an invisible OCR text layer (Tesseract, French).
It weighs 3.5 MB. The size check above will always flag it. Do not replace it with the HAL file.

## What Google Scholar requires

Source: https://scholar.google.com/intl/us/scholar/inclusion.html, read on 2026-12-20.
`tools/render-static.js` prints a warning for the first three points.

- The `citation_*` tags of a page count only if they give the title, the year and the full name
  of at least the first author. Initials do not count, hence `tools/author-names.json`.
- A PDF above 5 MB is not indexed. `hal-01088233.pdf` (Octarès, 2014) weighs 25.8 MB because of
  its photographs. Re-encoding them as JPEG without resampling still leaves 8.7 MB.
- A page with neither an abstract nor a full text is bare bibliographic data and is not included.
  `book-1` and `pre-1` are in that case until an abstract is added to `publicationAbstracts`.
- A PDF needs searchable text. All 79 have it since the OCR of `hal-00933541.pdf`.
- The guidelines state that `citation_pdf_url` "must refer to a file in the same subdirectory as
  the HTML abstract". Here the pages are under `p/` and the PDFs under `assets/fulltext/`. This
  has been left as it is, for two reasons. Moving the PDFs would break their existing addresses,
  which GitHub Pages cannot redirect. DSpace, which the same guidelines recommend, serves its
  record pages under `/handle/` and its PDFs under `/bitstream/`, so the rule is unlikely to be
  applied to the letter. If Scholar still attaches no PDF to these pages after several months,
  the change to try is to copy each PDF next to its page during the build.
- The guidelines offer no tag to choose which version of a work Scholar shows as the primary
  one. In Scholar, `site:jens-thoemmes.com` lists only the works for which this site is the
  primary version, so an empty result does not prove that nothing is indexed.
- Indexing problems on one's own site can be reported to scholar-support@google.com, with
  example URLs.

## Rights

The mirrored PDFs are HAL deposits. Depositing in an open archive does not by itself license
redistribution from a personal website, and the monographs (Octarès, Routledge, PUF, Lexington)
are where that gap is widest. To withdraw one item, delete its file from `assets/fulltext/`, its
line from `sitemap.xml`, and point its `fullText` back at `https://hal.science/<halId>/document`.

# Les Singuliers et Nouveaux Pourtraicts (1589)

The [draft TXT gallery](https://hideftextiles.github.io/sjonabok-data-vinciolo1589/) contains 44 draft grids from 37 pages. The first-pass report covers all 128 scan pages. Candidate grid fit and motif boundaries still need review.

This is the Clark Art Institute copy cited in the CEPR concordance, with the imprint dated 1589. Its first title page is missing. The local holding record is linked alongside the full Archive scan.

[Scan and copy IDs](books/scans.csv) identify each physical copy and its scan. [Chart source links](books/chart_sources.csv) attach readings to the source page. Future scans of this edition can be added to the same tables using a different scan ID.

We read the [Internet Archive scan](https://archive.org/details/lessingvliersetn00vinc) through its page download endpoint, requesting scale 2 for the Clark readings and scale 1 for the BnF inverted-crop readings. The [coverage ledger](metadata/coverage.json) records actual resolutions, exclusions and reader results. The [Sjónabók woodcut reader](https://github.com/HiDefTextiles/Sjonabok/tree/b01139c3b76e56953350c69b91016346e196ed89/books/woodcut.py) produced counted-grid candidates. The chart ledger identifies the layout per grid. For the BnF scan, the retry cropped the dense plate, inverted its grayscale values using the fifth and 88th percentiles of the crop, then fit horizontal and vertical pitch independently.

[Edition candidates](books/edition_candidates.csv) lists the folios for this copy cited in *Vinciolo—36 Years*. Folio and cell-level matching remain to be reviewed. The [1588 dataset](https://github.com/HiDefTextiles/sjonabok-data-vinciolo1588) covers a different edition of the work.

Public-domain designs. Source scans are linked. [Holding institution record](https://maca.contentdm.oclc.org/digital/collection/p16245coll11/id/62566).

The gallery shows 3 visually checked reconstruction pairs. The
[comparison ledger](books/comparisons.csv) links the original scan and
reconstruction. Where available it records the historical concordance folio.
Pairs with uncertain cell alignment appear without a difference overlay.

M08 matches the repeating panel on q i j v (scan n87). The gallery
compares a 36-column excerpt after vertical reflection.

M07 matches the repeating panel on q iii j v (scan n91). The gallery
compares the grid after vertical reflection.

## Licence

The grids, previews and metadata in this repository are released under the
[Creative Commons Attribution 4.0 International licence (CC BY 4.0)](LICENSE).
Credit: *Helga Ingimundardóttir, Háskóli Íslands (HiDef Textiles)*, and name the
source shown above.

The source manuscript or book is in the public domain. Photographs and scans of it
are not covered by this licence: they keep the terms of the institution that holds
them, as stated above.

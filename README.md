# ISMVL Authors Atlas

**Open the atlas: https://zebozebo702.github.io/ISMVL_atlas/**

A map of the people of **ISMVL (the IEEE International Symposium on Multiple-Valued Logic)**,
the meeting on logic, circuits and computing with more than two values, held every spring since 1971.

- Every circle is a person who wrote a paper at ISMVL.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's ISMVL papers and co-authors.
Type a name or a word of a title in the search box.

## What is inside

The atlas has the papers of 38 ISMVL symposia: ISMVL 1978 (8th) and every ISMVL from 1990 (20th)
to 2026 (56th). The other symposia (1971-1977 and 1979-1989) are named in the list, but their papers
are not in the atlas yet: dblp does not list them.
The exact numbers of the current build are in [`data/stats.json`](data/stats.json).

## Where the data come from

- **Papers and authors**: from **dblp**, the computer science bibliography (https://dblp.org/db/conf/ismvl/):
  every paper of the proceedings with its authors, read from the dblp XML dump (https://dblp.org/xml/).
  `tools/import_dblp.py` turns it into one text file per year in [`data/programs/`](data/programs/).
  Keynotes, invited papers and tutorials are marked as such and counted apart from the papers.
- **Dates and places** of the symposia: the dblp records of the proceedings.
  They are in [`data/workshops.yaml`](data/workshops.yaml).

## How a person is found

dblp gives every author an id of their own and keeps people with the same name apart.
The atlas follows dblp exactly: one dblp person is one circle, and the circle links to the person's
dblp page. If dblp is wrong (one person split in two, or two people joined), the fix is a line in
[`data/people.yaml`](data/people.yaml). Even better, tell dblp, so that every user of dblp gets the fix.

## Not in yet

- ISMVL 1971-1977 and 1979-1989: dblp does not list their papers.
- Sessions and session chairs (dblp lists the papers only).
- Affiliations.

## One of several conference atlases

This atlas is built with the same tools and the same data format as the other conference atlases
(for example the [IWLS Authors Atlas](https://github.com/ZeboZebo702/IWLS_ATLAS)). Every build also writes
[`docs/exchange.json`](docs/exchange.json) in the shared format described in
[`CONFERENCE-ATLAS.md`](CONFERENCE-ATLAS.md), so that a combined atlas can follow one person
across conferences.

## Building it again

```
pip install -r requirements.txt
python3 tools/import_dblp.py dblp-ismvl-all.tsv 1978 1990 1991 ... 2026   # the papers, from a dblp export
python3 tools/check_atlas.py           # are the data files correct?
python3 tools/build_atlas.py           # build docs/atlas.js, docs/exchange.json, data/*.csv, data/stats.json
python3 tools/build_atlas.py --layout  # the same, with new positions for everyone
```

The page uses [vis-network](https://visjs.github.io/vis-network/) for the drawing.

## Visit counter

The page counts visits with [GoatCounter](https://www.goatcounter.com/). It sets no cookies and
stores no personal data: only the page, the site a visitor came from, the country, the browser
and the screen size.

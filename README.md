# PASTE Authors Atlas

**Open the atlas: https://atlas-science.github.io/PASTE_atlas/**

A map of the people of **PASTE, the ACM SIGPLAN-SIGSOFT Workshop on Program Analysis for Software Tools and Engineering**: a workshop on tools that study programs: they find mistakes, or show how a program works.

- Every circle is a person who took part in PASTE.
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at PASTE.
Type a name or a word of a title in the search box.

## Where it was held

PASTE has its own organizers. It met in turn with PLDI and with FSE, a conference on software engineering.

| Host | Conference | Years in this atlas |
|---|---|---|
| PLDI | The ACM SIGPLAN Conference on Programming Language Design and Implementation | 1998, 2001, 2004, 2007, 2010, 2013 |
| FSE | The ACM Symposium on the Foundations of Software Engineering | 1999, 2002, 2005, 2008, 2011 |

## Where the data come from

- The papers and the names of the chairs come from dblp (https://dblp.org/db/conf/paste/). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the talks without a paper.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.

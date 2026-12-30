# MedSchoolX.pack

Course packs for MedSchoolX, a game that plays out medical school.

The packs are published as **releases** of this repository. Each release holds:

- `pack.json`: the list of courses, one row each, with title, languages, file name, version, size and sha256.
- `<course>.pak`: one file per course, holding everything that course needs in every language it has: the course
  text, its figures, and the source material the course was written from.

Nothing else is kept here. The course text, the tools that build the packs and the source material as it was fetched
are kept with the game.

## The file format

A `.pak` is one xz stream (LZMA2, CRC64) over a small container that starts with the line `MSXPAK1` and a JSON index
of the files inside. The game checks the sha256 from `pack.json` before it unpacks a file, and refuses a pack that
is damaged, cut short or that names a path outside its own folder.

## Licenses

The `LICENSE` file of this repository covers this page only. The material inside a pack is credited source by
source: every pack carries a `CREDITS.md` and, beside each source, a `SOURCE.md` that names the title, the authors,
the license and where the copy came from. Much of it is under Creative Commons licenses, some of them NonCommercial
or ShareAlike, and those terms apply to anyone who reuses it. The game is non-commercial.

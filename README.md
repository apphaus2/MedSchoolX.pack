# MedSchoolX.pack

Course content for [MedSchoolX](https://github.com/apphaus2/MedSchoolX), a non-commercial game that teaches
entry-level healthcare jobs: what the game shows for each course, in every language the course has, and the
source material it was written from.

This repository is being set up. The layout below is the plan; folders appear as they are filled.

## Layout

| Folder | What it holds |
| --- | --- |
| `courses/<course>/` | One pack per course, with every language inside it. |
| `courses/<course>/<language>.json` | The text of the course in one language: readings, lecture scripts, lab steps, exam questions and the phrases the game listens for. The game loads only the language in use. |
| `courses/<course>/figures/` | The figures of the readings. A figure with no words in it is shared by every language. |
| `courses/<course>/pack.json` | Which languages the pack has, its version, and which source backs which chapter or section. |
| `courses/<course>/CREDITS.md` | Title, authors, publisher and license of everything in the pack. |
| `sources/<language>/<source>/` | The source material itself, as text, one folder per book or document, with a `SOURCE.md` that gives its address, its license as the source states it, and the date it was fetched. The game does not download this part. It is for translators, reviewers and anyone who wants to check the game against its sources. |

A language appears in the game for a course only when that course's pack has it.

## Licenses

The `LICENSE` file of this repository (MIT) covers only what was written for it: the tools, the indexes and
this page. It does NOT cover the course text, the figures or the source material.

- Each source keeps its own license, stated in its `SOURCE.md`. They are open licenses: public domain,
  CC BY, CC BY-SA, CC BY-NC and CC BY-NC-SA.
- NonCommercial sources are here because MedSchoolX is non-commercial: it is not sold and carries no ads or
  purchases. Anyone who reuses this material must follow the license of each piece.
- ShareAlike text stays under its own license, and so does any translation of it.
- A source with no open license is not copied here. It is listed with its address and what the course took
  from it.

## Not a clinical reference

This is study material for a game. Do not use it to make decisions about the care of a real person.

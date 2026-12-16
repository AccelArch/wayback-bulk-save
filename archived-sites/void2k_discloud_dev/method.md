# How the list of URLs was obtained

The site has no `sitemap.xml`, so the list was built from the links on its own public pages,
then saved with `wayback_bulk_save.py`.

## Scope and permission

- **Scope:** the public pages of the Void 2K Brasil crew site, an NBA 2K community.
- **Permission:** the person responsible for the site gave permission on Discord, in
  December 2026.

## When

- 2026-11-27: the script's crawl mode followed the site's own links and found most of the
  pages.
- 2026-11-28: pages that had no capture in the Archive were sent again.
- 2026-12-03: a second pass for Season 3: the new game pages, the player pages and the
  ranking views.
- 2026-12-08: pages that still had no capture were sent again, and a new crawl of the site
  found 205 new links (games, Crew x Crew player pages and images), which were saved too.
- 2026-12-10 and 2026-12-11: two more crawls found 88 more links (new games, Crew x Crew player pages,
  one new player page), which were saved too.
- 2026-12-15 and 2026-12-16: another crawl found 164 more links (new games, Crew x Crew player
  pages and the new Void Night pages), which were saved too, along with three player pages that
  had answered "not found" before.

## What is in the list

Game pages (`/jogo/`), player pages (`/jogador/`), Crew x Crew pages (match-ups, crews, rounds, rankings, images and
player pages by nickname), ranking views, the legends, squad and live pages, the Void Night
pages, the builder and the other top-level pages.

Two addresses that answer "not found" on the site itself (one player page and one player card) are not counted in the totals.

## Privacy

The addresses of the player pages (`/jogador/`) contain Discord user IDs, and the Crew x Crew
player pages contain nicknames, as the site itself shows them. Anyone who wants to be removed
from this record can ask: see [Removal requests](../../README.md#removal-requests).
Removing a line here does not remove the snapshot from the Wayback Machine.


# Changelog

## 1.10 — 2026-12-12
- **Thumbnail size** is much lighter on the page. The site's column size is measured again only when a list really changes (window size, the site's styles), not every time; cards loaded while scrolling no longer make the script re-size the lists; the slider redraws the cards at most once a frame. In Firefox, on a home page with about 300 cards, a loaded batch of cards went from 100–180 ms of work to about 1 ms, and a ten-step slider drag from 1.4 s to 0.25 s.
- The lists take about 30% less space: entries no longer keep a link (it comes from the video key), stand-in titles or milliseconds in dates. Existing lists are converted once, on the first page after the update. **Export** still writes the links, now as full addresses.
- The windows with the lists are built when first opened instead of on every page.
- The file is smaller: the styles are written more compactly and the donation QR code is stored as 232 characters instead of about 3,000.

## 1.9.1 — 2026-12-12
- The script file has plain line endings again: 1.9 had switched it to Windows ones, with a stray extra one in the `@name` line. No changes in behavior.

## 1.9 — 2026-12-11
- The script's name and description are now also in Russian, Ukrainian, German, Spanish, Portuguese (Brazil), French, Italian, Polish, Turkish, Japanese, Chinese (Simplified) and Korean. Sleazy Fork and userscript managers show them in the reader's language. No changes in behavior.

## 1.8 — 2026-12-06
- **Thumbnail size** changes the size smoothly: the cards get exactly the size on the slider and a row holds as many as fit. Before, the cards were fitted to fill the row, so on narrower lists most slider positions gave the same size and it only jumped at a few points (on the Hottest page at about ×1.7).
- Fixed: on some pages only one column of cards looked enlarged and the others were covered. The site loads the styles of its video grid after the page, and the script had sized the list before them. Lists are now measured again when the site's styles load or the grid changes.
- The site's column size is measured with the cards at their usual size.
- The lists under the player stretch across the window only when that fits more cards in a row; otherwise they stay in line with the player.

## 1.7 — 2026-12-04
- Fixed: with **Thumbnail size** on, some videos on the home page were narrower than the others and the feed ran past the window edge. The site pins its ad block to the fourth column of the feed, which added an extra narrow column once the feed had fewer columns. Such pinned blocks now move into the last column, and back when the scale is turned off.

## 1.6 — 2026-12-04
- With **Thumbnail size** on, the lists under the player leave half a thumbnail of space at the window edges instead of reaching almost to them. In windows where the site leaves less space than that, the lists stay as the site made them.

## 1.5 — 2026-12-04
- **Words in title** is now called **Keywords filter**.
- New **Total hidden** counter under the filters: every video hidden on the page, including the length and keyword filters, which **All** doesn't count.
- **Thumbnail size** goes up to ×3 again.
- The keyword box and the size slider take the whole width of the panel.
- The `compilation` suggestion has no asterisk. A suggestion is not offered while the list has the same word with or without asterisks.

## 1.4 — 2026-12-04
- New filter: **Words in title**. Words and phrases are added as tags in a box in the panel, with suggestions under it (`compilation*`, `fart*`, `bts`, `behind the scenes`, `backstage`, `trans`, `gay`). A plain word matches the whole word, `word*` also matches longer words and `*word*` matches it anywhere.
- Fixed: with **Thumbnail size** on, the column of videos next to the player jumped to the left edge of the window, behind the player, and its thumbnails grew. It now stays in place at its own size.

## 1.3 — 2026-12-04
- With **Thumbnail size** on, the lists under the player stretch across the whole window, stopping at the column next to the player if it reaches down beside them.
- Cards are sized so that each row fills the list width, without empty space at the sides.
- Cards that the site moves into the column next to the player after the page loads keep their size too.

## 1.2 — 2026-12-04
- Bigger thumbnails line up from the left edge of the list instead of drifting to the middle.
- The column of videos next to the player keeps its size.
- **Thumbnail size** goes up to ×2 instead of ×3.
- **All** no longer switches the length filters, and its counter covers Ignored, Channels and Watched.

## 1.1 — 2026-12-04
- Length filters: **Shorter than** and **Longer than** with a box for minutes and presets (2, 5, 10, 30 and 10, 30, 60 minutes).
- **Thumbnail size**: a slider that makes video cards up to three times bigger.
- The panel is a little wider to fit the new rows.

## 1.0 — 2026-12-04
- First version, based on [FapHouse Cleaner](https://github.com/Common-Fool/Faphouse-cleaner) 1.11.
- Filters: ignored videos, blocked channels (channels, models, pornstars and users) and watched videos.
- Watched videos: the site's own "Watched" label plus the script's history, which records every video page you open.
- Import of the watched history from a browser history export or from the script's own JSON export.

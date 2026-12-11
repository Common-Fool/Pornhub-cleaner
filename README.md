# Pornhub Cleaner

📢 Updates and new projects: [Telegram channel](https://t.me/common_fool)

A free, open-source userscript for Tampermonkey and Violentmonkey that cleans up Pornhub video listings. It hides videos you've already watched, videos you've chosen to ignore, every video from channels you've blocked, videos with words you don't want in the title and videos that are too short or too long, keeps its own watch history and can make thumbnails bigger. You control all of it from a small panel in the corner of the page.

<p align="center">
  <img src="screenshots/panel.png" alt="Pornhub Cleaner control panel" width="180">
</p>

## Installation

1. Install a userscript manager:
   - [Tampermonkey](https://www.tampermonkey.net/) (Chrome, Edge, Firefox, Safari, Opera)
   - [Violentmonkey](https://violentmonkey.github.io/) (Chrome, Edge, Firefox)
2. Click this link to install the script:
   **[pornhub-cleaner.user.js](https://raw.githubusercontent.com/Common-Fool/Pornhub-cleaner/main/pornhub-cleaner.user.js)**

   Or install it from [Sleazy Fork](https://sleazyfork.org/scripts/609040-pornhub-cleaner), which is kept in sync with this repository.
3. Confirm the installation in your userscript manager, then open [pornhub.com](https://www.pornhub.com).

### Auto-updates

The script declares `@updateURL` and `@downloadURL` pointing to this repository. Your userscript manager checks for new versions on its own schedule (once a day by default in Tampermonkey) and installs them whenever the `@version` number goes up. To check right away, use **Check for userscript updates** in the Tampermonkey menu.

## Features

### Filters

Each filter has a checkbox and a live count of how many videos it is hiding on the current page.

| Filter | What it hides | Default |
|---|---|---|
| **Ignored** | Videos you added to your ignore list | On |
| **Channels** | All videos from channels, models and users you blocked | On |
| **Watched** | Videos the site labels "Watched", and videos in the script's own history | On |
| **Shorter than** | Videos shorter than the number of minutes you set | Off |
| **Longer than** | Videos longer than the number of minutes you set | Off |
| **Keywords filter** | Videos whose title has one of your words or phrases | Off |

The **All** master checkbox turns **Ignored**, **Channels** and **Watched** on or off at once; the length and title word filters below it are left as they are. It shows a partial state when only some of those three are on, and its counter shows how many videos they hide together.

**Total hidden** under the filters counts every video hidden on the page, by any filter.

### Video length

- Turn on **Shorter than** or **Longer than** and a box for the number of minutes appears next to it.
- While the box is empty, a row of presets sits under it: 2, 5, 10 and 30 minutes for **Shorter than**, 10, 30 and 60 minutes for **Longer than**. Click one to fill the box, or type any whole number of minutes yourself.
- With an empty box the filter hides nothing. The numbers are remembered when you turn a filter off.
- The **All** checkbox doesn't switch the length filters.

### Keywords filter

- Turn on **Keywords filter** and a box appears under it. Type a word or a phrase and press **Enter**: it becomes a tag, and every video with it in the title is hidden. Separate several words with commas to add them at once.
- Hover over a tag and click its **×** to remove it.
- Under the box there are suggestions: `compilation`, `fart*`, `bts`, `behind the scenes`, `backstage`, `trans`, `gay`. Click one to add it; it disappears from the suggestions.
- Case doesn't matter. How a tag matches:

  | Tag | Matches | Doesn't match |
  |---|---|---|
  | `gay` | the whole word only: *Gay guys* | *gayporn* |
  | `fart*` | words that start with it: *fart*, *farting* | *art farm* |
  | `*cam*` | words that have it anywhere: *webcam*, *camera* | |
  | `behind the scenes` | the phrase, also with hyphens or underscores: *behind-the-scenes* | *behind scenes* |

- The whole title is checked, even when the site cuts it short on the card.
- On a language version of the site the titles may be translated, so write the words in the language you see the titles in.
- The words are remembered when you turn the filter off. The **All** checkbox doesn't switch this filter.

### Thumbnail size

- Turn on **Thumbnail size** and a slider appears under it. It makes the video cards from their usual size up to three times as big, in steps of 0.1.
- The cards get exactly the size you set, and each row holds as many of them as fit; what is left of the row stays empty on the right. Titles and channel names keep their normal text size.
- On a video page the lists under the player (Related, Recommended, Playlist) stretch across the window when that fits more cards in a row, leaving half a thumbnail of space at each side. Otherwise they stay in line with the player. If the column next to the player reaches down beside them, they stop at that column instead of covering it.
- Blocks the site pins to a column of a list, like the ad block in the first row of the home page, move into the last column when the list gets fewer columns.
- The column of videos next to the player and the site's header menus keep their size: their layout depends on it.
- The thumbnails are the site's own small images, so they get softer the more you enlarge them.

### Ignoring videos and blocking channels

- **Ignore a video**: hover over a thumbnail and click the round **✕** button in its corner. The video disappears and is added to the ignore list.
- **Block a channel**: hover over a video and click the small **✕** next to the name of whoever uploaded it: a channel, a model, a pornstar or a user. Every video from them is hidden.

### Watched history

- Every video page you open is added to the history, and so is a video you open from a thumbnail with a left or middle click.
- Videos that carry the site's own "Watched" label are hidden as well. They are not copied into the script's history.
- Videos are matched by their `viewkey`, so they're recognized on every page and every language subdomain.
- **Import from history** (📥) reads a `.csv`, `.txt` or `.json` file and adds every video link in it to the history: an export of your browser history, or a file exported by this script. Duplicates are skipped.
- **Export** (📤) downloads your watched list as `pornhub_watched.json`.
- Duplicate and broken entries are removed automatically on page load.

### Managing lists

The links at the bottom of the panel open a window for each list:

- **Ignored videos**
- **Blocked channels**
- **Watched** (the 100 most recent are shown)

In each window you can open an entry, remove a single entry, or clear the whole list.

### Other details

- **Collapsible panel**: the ▼ / ▲ button collapses the panel to just its title. The state is remembered.
- **Sync between tabs**: settings and lists update live in every open Pornhub tab.
- **New videos are filtered as they appear**, for example when more related videos load.
- **Local storage only**: all data is kept in your userscript manager's storage and never leaves your browser.
- **Donation reminder**: about once a week a small banner in the bottom-left corner suggests supporting the project. Closing it or following one of its links hides it for another week. You can also open it any time with **Support the project** in the panel.

## FAQ

**How do I hide watched videos on Pornhub?**
The **Watched** filter is on by default. It hides the videos the site labels "Watched" and every video you open while the script runs. To also hide videos you watched before installing it, import your browser history.

**How do I block a channel, a model or a pornstar?**
Hover over a video and click the small ✕ next to the uploader's name. Every video from them is hidden.

**How do I hide videos by keywords or length?**
Turn on **Keywords filter** and type the words, or turn on **Shorter than** / **Longer than** and set the minutes.

**Is it free? Does it collect any data?**
It is free and open source under the MIT license. The script makes no network requests of its own, and all its data stays in your userscript manager's storage.

## Support the project

If the script is useful to you, you can support its development:

<p align="center">
  <img src="screenshots/donate.png" alt="Donation banner" width="250">
</p>

| Method | Link |
|---|---|
| Monobank (jar, any bank card) | [send.monobank.ua/jar/6m4nBQCW9B](https://send.monobank.ua/jar/6m4nBQCW9B) |
| Ko-fi | [ko-fi.com/commonfool](https://ko-fi.com/commonfool) |
| Crypto (NOWPayments) | [nowpayments.io/donation/commonfool](https://nowpayments.io/donation/commonfool) |

## Supported sites

- `https://www.pornhub.com/*` and every language subdomain (`de.pornhub.com`, `fr.pornhub.com`, …), matched by `https://*.pornhub.com/*`

## Notes

- The script relies on Pornhub's desktop page markup. If the site changes its layout, some filters may stop working until the script is updated. Please [open an issue](https://github.com/Common-Fool/Pornhub-cleaner/issues) if that happens.
- The mobile site (`m.pornhub.com`) uses different markup and hasn't been tested.
- A page made only of videos you've already seen, such as your watch history on the site, looks empty while the **Watched** filter is on. Turn the filter off to see it.

## Other scripts

- [FapHouse Cleaner](https://github.com/Common-Fool/Faphouse-cleaner): the same idea for FapHouse. Hides premium, paid, Ultra and VR videos, ignored videos and channels, watched videos and ad blocks.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)

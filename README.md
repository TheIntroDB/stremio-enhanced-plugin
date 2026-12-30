<img align="right" width="88" src="https://raw.githubusercontent.com/TheIntroDB/.github/main/integrations/stremio.png" alt="Stremio">

[![License](https://img.shields.io/github/license/TheIntroDB/stremio-enhanced-plugin?style=flat-square&logo=gnu&logoColor=4ade80&label=License&labelColor=0d0d0d&color=038939)](https://github.com/TheIntroDB/stremio-enhanced-plugin/blob/main/LICENSE)

[![Stars](https://img.shields.io/github/stars/TheIntroDB/stremio-enhanced-plugin?style=flat-square&logo=github&logoColor=4ade80&label=Stars&labelColor=0d0d0d&color=038939)](https://github.com/TheIntroDB/stremio-enhanced-plugin/stargazers)
[![Issues](https://img.shields.io/github/issues/TheIntroDB/stremio-enhanced-plugin?style=flat-square&logo=github&logoColor=4ade80&label=Issues&labelColor=0d0d0d&color=038939)](https://github.com/TheIntroDB/stremio-enhanced-plugin/issues)
[![Last commit](https://img.shields.io/github/last-commit/TheIntroDB/stremio-enhanced-plugin?style=flat-square&logo=git&logoColor=4ade80&label=Last%20commit&labelColor=0d0d0d&color=038939)](https://github.com/TheIntroDB/stremio-enhanced-plugin/commits)
[![Discord](https://img.shields.io/discord/1457550295742812307?style=flat-square&logo=discord&logoColor=4ade80&label=Discord&labelColor=0d0d0d&color=038939)](https://discord.com/channels/1457550295742812307/1457550298255200380)

### TheIntroDB – Stremio Enhanced Plugin

---

Adds skip intro, recap, credits, and preview segment buttons to stremio enhanced.

---

## Installation

1. **Install [Stremio Enhanced Electron Wrapper](https://github.com/REVENGE977/stremio-enhanced) or [Stremio Enhanced Chrome Extension](https://github.com/Dxrmy/stremio-enhanced-chrome)** which allows for UI modifications.

2. **Add the TheIntroDB plugin**

   * Open Stremio Enhanced.
   * Go into **Settings** and scroll all the way to the bottom.
   * Click on "Community Plugins & Themes"
   * Find TheIntroDB and install
   
   OR
   
   * Open the **Plugins** folder.
   * Download `tidb.plugin.js` from [Releases](https://github.com/TheIntroDB/stremio-enhanced-plugin/releases) and place it into the plugins folder.
   * **Enable** TheIntroDB plugin in settings

---

## Anime

Anime catalogs in Stremio identify a title by its [Kitsu](https://kitsu.io) id (`kitsu:46474`), which
is not an id space TheIntroDB resolves. The plugin asks Kitsu for that entry's own mappings to
MyAnimeList, AniList and AniDB, and then looks the episode up with that id — so a **Kitsu-keyed
catalog** (e.g. [Anime Kitsu](https://stremio-addons.com/anime-kitsu.html)) gets segments like any
other series.

* Pick the **Kitsu metaitem** in Stremio's anime catalogs when you watch anime. An IMDb metaitem for
  a series is still looked up by its IMDb id, exactly as before.
* The episode number is the catalog's own episode (`S1E5` is episode 5 of that entry). An anime id
  addresses one episode of one entry, so the plugin never sends a season, and an anime **film** is
  looked up without an episode.
* Where the API cannot state a category — an episode the mapping places nowhere, or one it says is
  combined with another — there is no skip button rather than a guess.
* One Kitsu request per anime per reload (its mappings are cached); a lookup that fails is retried on
  the next episode.

This needs an API that accepts anime ids (`/v4`, 4.1.0 or later). Against an older API the anime
lookup finds nothing, and IMDb- or TVDB-keyed titles keep working.

---

## Contrubution:
Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

---

## License

**GNU General Public License v3.0 or later** (`GPL-3.0-or-later`) — see [LICENSE](LICENSE) for the full text.

> This program is free software: you can redistribute it and/or modify it under the
> terms of the GNU General Public License as published by the Free Software
> Foundation, either version 3 of the License, or (at your option) any later version.
>
> This program is distributed in the hope that it will be useful, but WITHOUT ANY
> WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A
> PARTICULAR PURPOSE. See the GNU General Public License for more details.

Every source file carries `SPDX-License-Identifier: GPL-3.0-or-later`. The "or later" grant is deliberate: it lets the project adopt a future GPL version without re-licensing from every contributor.

---

<p align="center">
  <a href="https://theintrodb.org"><img src="https://raw.githubusercontent.com/TheIntroDB/theintrodb-assets/main/badge.png" alt="TheIntroDB" width="44" height="44"></a>
  <br><br>
  <sub><b>TheIntroDB</b> · community-submitted intro, recap, credits and preview timestamps for your media server<br>
  <a href="https://theintrodb.org">theintrodb.org</a> · <a href="https://github.com/TheIntroDB">GitHub</a> · <a href="https://discord.com/channels/1457550295742812307/1457550298255200380">Discord</a></sub>
</p>

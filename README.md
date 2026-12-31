# Genre Column

See a genre beside each track in wide Spotify desktop playlists and Liked Songs. Hover over a genre to see its source and any additional tags. The column is display-only.

<img src="https://raw.githubusercontent.com/mohankamath/spicetify-genre-column/main/preview.png" alt="Illustrated track list with Genre between Title and Time" width="540">

*Illustrated preview using real extension output. Artwork and highlighting are illustrative. The installed column follows your Spotify theme.*

## Install

With [Spicetify](https://spicetify.app/) and [Marketplace](https://github.com/spicetify/marketplace) installed, open **Marketplace → Extensions**, search for **Genre Column**, and install. Reload Spotify if prompted. Use only one installation method.

### Manual installation

Download [genre-column.js](https://raw.githubusercontent.com/mohankamath/spicetify-genre-column/main/genre-column.js). Run `spicetify -c` to locate your configuration file and place the script in the **Extensions** folder next to that configuration file. On Windows the usual location is `%APPDATA%\spicetify\Extensions`.

```sh
spicetify config extensions genre-column.js
spicetify apply
```

To remove a manual installation or switch to Marketplace, run the following commands. If installed via Marketplace, uninstall from its Extensions tab instead.

```sh
spicetify config extensions genre-column.js-
spicetify apply
```

## How genres are chosen

By default, the first linked artist supplies the estimate. The bundled index covers 305,595 artists. It uses the first ten characters of the Spotify artist ID. These prefixes were checked against the source dataset, though newer IDs can theoretically collide. For unknown artists, the extension can query online services. A song match takes priority when enabled. Genres vary across sources, and different recordings by one artist may share an estimate.

## Settings and privacy

Open your Spotify profile menu to change these settings. No key is required for the default setup.

| Setting | Default | Data sent |
| --- | --- | --- |
| Genre · Missing artists via MusicBrainz and Apple | On | For missing artists, MusicBrainz receives a Spotify artist URL and may receive a MusicBrainz ID. Apple receives the artist name. This switch also controls Last.fm artist requests. |
| Genre · Look up songs on Apple | Off | Apple receives the artist name and track title for visible rows, including artists in the offline index. Album matching happens locally. |
| Genre · Last.fm API key | Unset | If configured and missing-artist lookups are on, Last.fm receives the artist name and your API key. |

Spotify may receive artist IDs for missing entries even when both external lookup switches are off. Online requests can run in parallel. Each service can see your IP address. The extension has no analytics server.

To use Last.fm, [create an API account](https://www.last.fm/api/account/create), paste the 32-character API key into **Genre · Last.fm API key**, and save. Keep your shared secret private. The key is stored in plain text in Spotify's local storage, which other extensions may access. Save a blank field to remove the key.

The extension stores settings and up to 2,500 lookup results locally. Song cache keys can include track titles and albums. Successful results expire after 30 days, empty results after 24 hours and errors after five minutes. Expired entries are ignored and cleared on a later cache write. Uninstalling may leave local settings and cached results behind.

## Troubleshooting

- **No column** — Widen the playlist or collapse a sidebar. The track list needs at least 720 or 920 pixels, depending on its columns. Some themes and Spotify layouts use a different grid.
- **…** — A lookup is queued. Keep the row visible. Requests are spaced out to limit traffic.
- **—** — Hover for details. Some tracks have no artist link or a provider has no matching data.
- **Unexpected genre** — Hover to check the source. Try the optional song lookup. Artist names can be ambiguous.

[Report an issue](https://github.com/mohankamath/spicetify-genre-column/issues) with your Spotify and Spicetify versions and an example track. Omit API keys and account details.

## Data credits

The embedded index adapts Yamac Eren Ay's [Spotify Dataset 1921-2020, 600k+ Tracks](https://www.kaggle.com/datasets/yamaerenay/spotify-dataset-19212020-600k-tracks), sourced from the Spotify Web API. The original and modified data are distributed under the [Community Data License Agreement – Sharing – Version 1.0](https://cdla.dev/sharing-1-0/). The index filters artists.csv to artists with genres, shortens artist identifiers and encodes repeated genre groups. The data license applies to the dataset only.

Independent community extension by [mohankamath](https://github.com/mohankamath). No affiliation with Spotify, Spicetify or the metadata providers.

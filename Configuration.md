# Configuration

Everything is environment variables. The Plex provider API has no Plex-side
preferences UI, so there is nowhere else for settings to live.

Nothing on this page is required. With every variable unset, the provider runs
against TVmaze's public API with the defaults below. `.env.example` in the repo
carries the same list with comments.

## Credentials (optional)

| Variable | Default | What it does |
|---|---|---|
| `TVMAZE_API_USER` | | Your TVmaze username. For Premium members |
| `TVMAZE_API_KEY` | | Your TVmaze API key, paired with the username |

The public API this provider uses is open, so there's no key to get. If you
are a TVmaze Premium member and want requests sent as you, set both. They go
with every request as HTTP basic auth.

The two go together. With only one set, requests go out without either, and
the startup log says so:

```
WARNING tvmaze_provider.app: TVMAZE_API_USER and TVMAZE_API_KEY go together; with only one set, requests go out without credentials
```

If TVmaze turns them down, that's logged once and the provider carries on
without them, since nothing it does needs them:

```
ERROR tvmaze_provider.tvmaze: TVmaze rejected TVMAZE_API_USER/TVMAZE_API_KEY; continuing without them
```

Neither value is ever logged, echoed in a response, or written to disk.
`/health` reports only whether they're set, as `apiKeyConfigured`.

## fanart.tv artwork (optional)

| Variable | Default | What it does |
|---|---|---|
| `FANART_API_KEY` | | A fanart.tv project API key. Turns the artwork on |
| `FANART_CLIENT_KEY` | | A fanart.tv VIP member's personal key, sent along with it |
| `FANART_LANGUAGES` | `en,00` | Art languages to prefer after Plex's own. `00` is textless |
| `FANART_MAX_PER_TYPE` | `20` | Most images of each kind to send. `0` for no limit |
| `FANART_CACHE_TTL` | `86400` | Seconds to keep a show's fanart.tv record |
| `FANART_TIMEOUT` | `10` | Seconds to wait for fanart.tv |
| `FANART_API_BASE` | `https://webservice.fanart.tv/v3` | |

TVmaze's own images give you posters and backgrounds. With a fanart.tv key
(free at [fanart.tv](https://fanart.tv/)), fanart.tv's art is added too,
including the two things TVmaze has nothing for: Logo and Square Art. Plex
lists all of it under the show's **Edit → Poster / Background / Logo / Square
Art**, and season posters under each season's Edit.

| fanart.tv | Plex |
|---|---|
| `tvposter` | Poster |
| `showbackground` | Background |
| `hdtvlogo`, `clearlogo` | Logo |
| `tvsquare` | Square Art |
| `seasonposter` | Season poster, aired order only |
| `seasonthumb` | Season background, aired order only |

fanart.tv finds shows by their TheTVDB id, which TVmaze has for most shows. A
show without one gets TVmaze's art only. TVmaze's poster and background stay
first, so they stay the defaults; fanart.tv's are there to pick. Within each
kind, Plex's language comes first, then `FANART_LANGUAGES` in order, most
liked first. Backgrounds put textless art first. Art in other languages is
only used when there's nothing in a wanted one.

fanart.tv numbers seasons the way aired order does, so a season in an
alternate order gets no fanart.tv art rather than art for a different season.

Put the key here, not in a separate fanart.tv provider in the agent. Plex
builds the Edit lists from the primary provider only; an additional provider
can only fill a slot that's empty, with its first image.

Art is never worth failing a request over. If fanart.tv is slow or down, the
provider tries once more, then leaves fanart.tv alone for
`TVMAZE_NEGATIVE_CACHE_TTL` seconds and sends TVmaze's art on its own. A
show fanart.tv has nothing for is remembered as such. The keys are never
logged or echoed; `/health` shows `fanart.enabled` and the cache counters.

## Ordering

| Variable | Default | What it does |
|---|---|---|
| `TVMAZE_FULL_ORDERS_ONLY` | `false` | `true` only lists an alternate order if it has every released episode |

Some of TVmaze's alternate lists stop short of the show. By default those are
still offered, and if you pick one, the episodes it's missing come up without
metadata. Turn `TVMAZE_FULL_ORDERS_ONLY` on to hide them. Specials and
episodes that haven't aired yet don't count, so a show that's still airing
keeps a list that's complete up to now.

Plex stores each show's list of orders, so a change to this setting shows up
in a show's menu only after a **Refresh Metadata** on that show.

The order itself isn't configured here. It's picked per show in Plex, under
**Edit → Advanced → Episode ordering**. See [Episode Ordering](Episode-Ordering).

## Specials

| Variable | Default | What it does |
|---|---|---|
| `TVMAZE_INCLUDE_SPECIALS` | `true` | Put specials in season 0 |
| `TVMAZE_INSIGNIFICANT_SPECIALS` | `false` | Include the specials TVmaze marks as insignificant |

TVmaze gives specials no episode number, so the provider numbers them itself:
season 0, earliest air date first. That numbering is this provider's own and
may not match how your season 0 files are named, especially if another tool
named them from TheTVDB's numbering. If it gets in the way, turn specials off.

TVmaze sorts its specials into significant and insignificant. Insignificant
ones are recaps, previews and the like, and they're left out unless you turn
`TVMAZE_INSIGNIFICANT_SPECIALS` on. It only has an effect while
`TVMAZE_INCLUDE_SPECIALS` is on.

See [Episode Ordering](Episode-Ordering#specials) for how this works in
alternate orders.

## Language

There's no language setting. TVmaze keeps one version of each show's text,
mostly English, so there's nothing to choose between.

Plex sends each library's language and certification country with every
request. This provider doesn't use either: a library set to German still gets
TVmaze's text, and since TVmaze has no age ratings, no content rating is sent.

## Matching

| Variable | Default | What it does |
|---|---|---|
| `TVMAZE_MATCH_BY_ID_HINT` | `true` | Use ids in folder and file names, and ids other agents left on the library |
| `TVMAZE_MATCH_BY_FILENAME` | `true` | Fall back to the filename when no title hint arrives |
| `TVMAZE_STRIP_PATH` | `true` | Use only the last path segment of a filename hint |
| `TVMAZE_MAX_RESULTS` | `20` | Automatic-match candidate cap |
| `TVMAZE_MAX_PAGE_SIZE` | `500` | Ceiling on a children page |

A provider cannot influence Plex's scanner at all, so an id in the folder name
is the only reliable way to pin a show that keeps matching wrong. Three kinds
work: `{tvmaze-180}`, `{tvdb-78874}` and `{imdb-tt0303461}`. TheTVDB and IMDb
ids are resolved through TVmaze's `/lookup/shows`, which covers Sonarr-managed
folders that carry a TheTVDB id. TVmaze can't look up TMDB ids, so a
`{tmdb-…}` hint is ignored and the show is searched by title.

The same setting covers ids Plex passes on from a library's previous agent:
`tvdb://78874`, `com.plexapp.agents.thetvdb://78874?lang=en`, the TheTVDB
provider's own GUIDs, HAMA's `com.plexapp.agents.hama://tvdb-78874` (and
`tvdb2-` to `tvdb4-`), `imdb://` and a bare `tvdb-78874`. This provider's own
GUIDs are always used, whatever this setting says.

`TVMAZE_MATCH_BY_FILENAME` also covers seasons. When a season match carries no
id the provider can read and no show title, the show's folder name is
searched instead.

A trailing `(US)` or `(UK)` on a title or folder is taken off before
searching, since TVmaze's search finds nothing for "Shameless (US)", and is
then used to choose that country's show. A year only counts in brackets,
"Firefly (2002)", or in a release-style filename such as
`Firefly.2002.S01E01.mkv`, so a show called 1923 isn't searched as a year. A
search that finds nothing is tried once more without punctuation, for folder
spellings like "Harry Potter - Wizards of Baking".

A season matched by title only goes to a show with that name, and is left
unmatched rather than guessed when same-named shows can't be told apart by
the year Plex sends or a country tag. [Troubleshooting](Troubleshooting#wrong-show-matched)
has the details.

### Match scores

Plex applies the top result of an automatic match whatever its score, so
an automatic match only gets results the provider is sure of. Fix Match
still lists every result, best first. The scores, the same as the TheTVDB
provider's:

| Result | Score |
|---|---|
| Named like the title, within a year of its year (or no year given) | 100, then 98, ... down to 82 |
| Named like the title, no year on TVmaze | 75 |
| Named like the title, years off, or from another country than a `(US)` tag says | 60 |
| Anything else | 50 and down |

Only 82 and up counts as sure. A show TVmaze doesn't have is left unmatched
rather than matched to whatever its search returned first; Fix Match lists
those results, scored as guesses. "Named like" allows for a leading "The",
"A" or "An" and "&" written as "and": "Fall Guy" is TVmaze's "The Fall Guy".
A show named exactly as written comes ahead of one that only matches that
way. Results within a year of the folder's year rank first, so a folder that
says 2023 for a show that premiered in 2024 isn't beaten by an older show of
the same name.

When TVmaze finds nothing named like the title, it's searched again without
a leading article, with "&" as "and" and as a space, and without its last
one to three words, keeping only shows named like the whole title. A long
title that finds nothing at all is tried in pieces, the part after a colon
or dash first, keeping only shows whose name holds every piece.

Plex keeps an item's ids after an Unmatch and sends them with the next
match, so a wrong match used to come straight back. An id that arrives with
the item (a `tvdb://`, `imdb://` or this provider's own guid) is only used
when the show fits the item: within a year of its year, or, with no year,
named like its title. An id written in the folder or file name, like
`{tvmaze-180}`, was put there on purpose and is always used.

A title with a slash, like "Love/Hate", is a title, not a path. A year is
read from a release-style filename's last year before its tags, so
`The.Expanse.2015.S01E01.mkv` is 2015 and `1923.S01E01.mkv` has no year.

## Metadata shaping

| Variable | Default | What it does |
|---|---|---|
| `TVMAZE_INCLUDE_CAST` | `true` | The cast, as Plex's `Role` |
| `TVMAZE_INCLUDE_CREW` | `true` | Crew under `Writer`, `Director` and `Producer` |
| `TVMAZE_EPISODE_PEOPLE` | `true` | Guest stars, writers and directors on every episode of a show refresh |
| `TVMAZE_EPISODE_PEOPLE_BUDGET` | `30` | Most seconds one request spends fetching them |
| `TVMAZE_GUID_IMDB` | `true` | The show's IMDb id in its `Guid` list |
| `TVMAZE_GUID_TVDB` | `true` | The show's TheTVDB id in its `Guid` list |
| `TVMAZE_THEME_MUSIC` | `false` | A `theme` from Plex's theme library. Off from 1.2.1: see below |
| `TVMAZE_THEME_BASE` | `https://tvthemes.plexapp.com` | Where themes are looked up |
| `TVMAZE_THEME_CACHE_TTL` | `604800` | How long a show's theme check is remembered, seconds |
| `TVMAZE_MAX_CAST` | `40` | Cap on cast entries |
| `TVMAZE_COLLECTIONS_FROM_NETWORKS` | `false` | A collection per network or streaming service |
| `TVMAZE_COLLECTIONS_FROM_GENRES` | `false` | A collection per genre |

Cast thumbnails are the actor's own photo, falling back to the character's
picture when TVmaze has no photo. That's the same as `TVDB_CAST_IMAGE_TYPE=person`
on the TheTVDB provider. An actor credited with two characters gets one entry,
with both: "Mal / Twin".

Crew goes under its own headings, by TVmaze's job name:

| TVmaze job | Plex |
|---|---|
| Creator, Developer, Writer, Story By, Teleplay By | Writer |
| Director | Director |
| Executive Producer, Producer, Showrunner | Producer |

The job is kept as the role where the heading doesn't already say it: Joss
Whedon is under Writer as "Creator". Everything else on TVmaze's crew lists
(casting, art direction, associate and line producers, music) has no Plex
heading and isn't sent. Before 1.2.0 crew was off by default and went into the
cast list; set `TVMAZE_INCLUDE_CREW=false` to leave it out.

The show's network, or its streaming service when it has no network, fills
Plex's `Network`, and that network's country fills `Country`. `studio` is
still set to the same name, as before.

Each show, and each match result, carries a `Guid` list with the show's IMDb
and TheTVDB ids (`imdb://tt0303461`, `tvdb://78874`). Seerr reads ids only
from this list, and Kometa, Tautulli and the like read it too. TVmaze has no
TMDB ids, so there's no `tmdb://`. Each id has its own switch; a value that
isn't a valid id is left out.

### Theme music

Plex keeps a library of show themes keyed by the TheTVDB id, and its provider
docs use exactly that URL for a show's `theme`. TVmaze has the TheTVDB id for
most shows, so the provider checks whether Plex has a theme for it and sends
the URL if so. The answer, either way, is remembered for
`TVMAZE_THEME_CACHE_TTL`. A show without a TheTVDB id gets no theme. A failed
check isn't remembered, so the next refresh tries again.

From 1.2.1 this is off by default. As of December 2026, `tvthemes.plexapp.com`
answers every request with a Cloudflare block page (HTTP 403), from home
connections, servers and VPNs alike, so the checks found nothing and only
cost time. Turn it on with `TVMAZE_THEME_MUSIC=true` if that changes. When the
theme library refuses a request, or answers with a web page instead of audio,
the provider logs one warning and leaves it alone for
`TVMAZE_NEGATIVE_CACHE_TTL` seconds rather than asking again for every show.

### Episode people

Each TVmaze episode record carries the episode's guest cast and guest crew.
On a single-episode refresh they're always sent: guest stars as `Role`,
writers and directors under their headings. TVmaze's episode *lists* don't
carry them, and a show refresh only reads lists, so filling every episode
costs one more TVmaze call per episode. That's what `TVMAZE_EPISODE_PEOPLE`
does, on by default from 1.3.0 (the TheTVDB provider turned its own on too).
The calls are paced like the rest and cached for `TVMAZE_EPISODE_CACHE_TTL`.

TVmaze allows about two calls a second, so a cold 250-episode season would
take two minutes, and Plex gives up on a request after about 90 seconds. So
each request spends at most `TVMAZE_EPISODE_PEOPLE_BUDGET` seconds fetching
people. Episodes already cached always get theirs; the ones past the limit go
out without people this time and get them on a later refresh, once the cache
has them. The log says how many were left (`episode people: N of M episodes
left for a later refresh`). A call that fails leaves that episode without
people; it never fails the list. Set `TVMAZE_EPISODE_PEOPLE=false` to save
the calls.

## Rate limit and caching

| Variable | Default | What it does |
|---|---|---|
| `TVMAZE_RATE_LIMIT` | `20` | Calls allowed per window |
| `TVMAZE_RATE_WINDOW` | `10` | The window, in seconds |
| `TVMAZE_CACHE_TTL` | `3600` | General responses |
| `TVMAZE_EPISODE_CACHE_TTL` | `86400` | Episode lists and alternate lists |
| `TVMAZE_NEGATIVE_CACHE_TTL` | `300` | How long a known-absent record is remembered |
| `TVMAZE_CACHE_MAX_ENTRIES` | `2000` | Hard ceiling, oldest evicted first |
| `TVMAZE_CACHE_FILE` | | Also keep the cache in this file. Off unless set |
| `TVMAZE_CACHE_FILE_MAX_MB` | `500` | Size cap for that file, oldest dropped first |

TVmaze allows at least 20 calls every 10 seconds from one IP address and
answers `429` past that. The provider paces its own calls to stay inside that
window, across all threads. If a `429` arrives anyway, it waits as long as
TVmaze's `Retry-After` says (or backs off if there isn't one) and tries again.
A `429` is never cached and never reported to Plex as "not found". `/health`
counts them as `rateLimited`.

If something else on the same IP address also calls TVmaze, lower
`TVMAZE_RATE_LIMIT` to leave room for it.

TVmaze caches most of its own output for an hour, so caching here for an hour
loses nothing. Episode lists change rarely and are what Plex asks for most, so
they're kept for a day.

Misses are cached too. Plex retries a failed image lookup hard (eight times in
a row, observed), and without remembering the absence each retry would be a
fresh call for a record already known to be missing.

Transport failures, `5xx` and `429` are deliberately **not** cached as
negative: a blip should not make a show look absent for the next five minutes.

`/health` reports live counters: hits, misses, negative hits, hit rate,
evictions, upstream calls, coalesced requests and rate-limit waits.

### Keeping the cache in a file

The cache lives in memory, so a restart or an update starts it empty, and
the next library refresh fetches everything from TVmaze again at 20 calls
per 10 seconds. With `TVMAZE_CACHE_FILE` set, the cache is kept in that
SQLite file as well. Memory stays in front with the same TTLs; the file only
answers what memory doesn't have, and every entry keeps the time it was first
stored, so a restart never makes anything live longer than it would have.
fanart.tv's cache shares the file. Entries are compressed, and the file is
capped by `TVMAZE_CACHE_FILE_MAX_MB`, oldest dropped first.

In Docker, mount a folder on `/data` and set `TVMAZE_CACHE_FILE=/data/cache.db`.
The container runs as uid 1000, so a bind-mounted folder must be writable by
it (`sudo chown 1000:1000 data`); a named volume works as it is. The compose
file has the lines, commented out. On Windows, a plain name such as
`TVMAZE_CACHE_FILE=tvmaze-cache.db` puts the file next to the exe.

Nothing that goes wrong with the file stops the provider. A folder it can't
write to, a full disk or a locked file turns the file off with one log line
and the cache carries on in memory; `/health` shows `cache.file.enabled` and
the reason. A damaged file is moved aside to `cache.db.bad` and a new one
started. The file layer is ported from the TheTVDB provider.

## Service

| Variable | Default | What it does |
|---|---|---|
| `TVMAZE_API_BASE` | `https://api.tvmaze.com` | Upstream base URL |
| `TVMAZE_USER_AGENT` | `tvmaze-provider (+https://github.com/o51r15/TVmaze-Provider)` | Sent with every request. TVmaze asks clients to set one of their own |
| `TVMAZE_TIMEOUT` | `30` | Per-request timeout, seconds |
| `TVMAZE_RETRIES` | `3` | Attempts on a transport failure, `5xx` or `429` |
| `TVMAZE_IDENTIFIER` | `tv.plex.agents.custom.tvmaze` | The provider's identifier. Changing it means every show has to match again |
| `TVMAZE_TITLE` | `TVmaze` | The agent name in Plex, and the start of each order's name in the Episode ordering menu |
| `TVMAZE_VERSION` | `1.2.1` | Reported in the manifest |
| `TVMAZE_LOG_LEVEL` | `INFO` | `DEBUG` logs every request Plex sends, including the match hints and the order it asked for |

`TVMAZE_IDENTIFIER` must start with `tv.plex.agents.custom.` or Plex rejects
the registration.

## Windows

The Windows exe reads every setting on this page from `tvmaze-provider.env`
next to itself, plus four of its own:

| Variable | Default | What it does |
|---|---|---|
| `TVMAZE_HOST` | `0.0.0.0` | Address to listen on |
| `PORT` | `8082` | Port to listen on |
| `TVMAZE_LOG_FILE` | `true` | Also log to `tvmaze-provider.log`, rolled at 5 MB, three kept |
| `TVMAZE_LOG_LEVEL` | `INFO` | Same as Docker |

`windows/README.md` in the repo covers running it, and running it next to the
Docker provider.

## A note on int settings

These are read at import. A non-numeric value falls back to the default and
says so on stderr rather than killing the container with a bare `ValueError`
naming no variable:

```
TVMAZE_TIMEOUT='notanumber' is not a number; using 30
```

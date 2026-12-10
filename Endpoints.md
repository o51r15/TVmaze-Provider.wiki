# Endpoints

The service listens on **8082**. Everything Plex uses is under `/tvmaze`. The
operator endpoints are at the top level.

Sample output on this page is copied from a running 1.0.1 instance.

## Operator endpoints

### `GET /health`

Whether the service is up, the settings that change behaviour, and the cache
counters. There are no credentials in it, only whether they're set, so it's
safe to paste into an issue.

```json
{
  "apiKeyConfigured": false,
  "attribution": "Data from TVmaze (https://www.tvmaze.com), CC BY-SA 4.0",
  "cache": {
    "coalesced": 0,
    "entries": 19,
    "episodeTtl": 86400,
    "evictions": 0,
    "hitRate": 0.457,
    "hits": 32,
    "maxEntries": 2000,
    "misses": 38,
    "negativeHits": 0,
    "negativeTtl": 300,
    "rateLimited": 0,
    "ttl": 3600,
    "upstreamCalls": 19,
    "upstreamErrors": 0
  },
  "fullOrdersOnly": false,
  "orders": "/orders?show=<tvmaze show id>",
  "provider": {
    "identifier": "tv.plex.agents.custom.tvmaze",
    "path": "/tvmaze",
    "title": "TVmaze",
    "version": "1.0.1"
  },
  "selftest": "/tvmaze/selftest?q=<show>",
  "specials": {
    "include": true,
    "insignificant": false
  },
  "status": "ok"
}
```

`upstreamCalls` is the number to watch. Once the cache is warm it should sit
well below the number of requests Plex makes. Right after a restart the cache
is empty, so the first scan shows a low hit rate and lots of calls. Judge it
after it's been running a while.

`coalesced` counts requests that waited for an identical request already in
flight instead of making their own call. `rateLimited` counts the times TVmaze
answered `429` and the provider had to wait.

### `GET /orders?show=<tvmaze id>`

The orders one show offers, exactly as Plex will list them, with episode
counts per season. The TVmaze id is the number in the show's tvmaze.com
address: Firefly is `https://www.tvmaze.com/shows/180/firefly`.

```json
{
  "fullOrdersOnly": false,
  "orders": [
    {
      "episodes": 14,
      "id": "tvmazeAiring",
      "key": "aired",
      "kind": "aired",
      "label": "Aired Order",
      "seasons": {
        "1": 14
      }
    },
    {
      "episodes": 14,
      "id": "tvmazeAlt1",
      "key": "alt1",
      "kind": "dvd",
      "label": "DVD Release",
      "seasons": {
        "1": 14
      }
    }
  ],
  "show": 180,
  "status": "ok"
}
```

Without `?show=` it answers `400`, and with an id TVmaze doesn't have, `404`.
This is the quickest way to see why an order is or isn't in a show's menu.

### `GET /tvmaze/selftest?q=<show>`

Walks the whole chain for one show: search, the show record, every order it
offers, and the documents Plex would get. If something's broken it tells you
which step. `q` defaults to Firefly if you leave it off.

```json
{
  "apiKeyConfigured": false,
  "identifier": "tv.plex.agents.custom.tvmaze",
  "query": "Firefly",
  "status": "ok",
  "steps": {
    "mapped": {
      "firstEpisode": {
        "index": 1,
        "parentIndex": 1,
        "ratingKey": "ep-12995-aired",
        "title": "The Train Job"
      },
      "missingFields": [],
      "show": {
        "ratingKey": "show-180",
        "seasonTypes": [
          "tvmazeAiring",
          "tvmazeAlt1"
        ],
        "title": "Firefly",
        "year": 2002
      }
    },
    "orders": [
      {
        "episodes": 14,
        "id": "tvmazeAiring",
        "label": "Aired Order",
        "seasons": {
          "1": 14
        }
      },
      {
        "episodes": 14,
        "id": "tvmazeAlt1",
        "label": "DVD Release",
        "seasons": {
          "1": 14
        }
      }
    ],
    "search": {
      "name": "Firefly",
      "resultCount": 5,
      "showId": "180"
    },
    "show": "ok"
  }
}
```

Run this first after changing anything. `missingFields` lists any mapped field
that came back empty, which is how you tell a gap in TVmaze's data from a bug
here.

## Plex-facing endpoints

### `GET /tvmaze`

The manifest, a `MediaProvider` document. Plex fetches it when you add the URL
under **Settings → Metadata Agents → Add Provider**.

```json
{
  "MediaProvider": {
    "Feature": [
      {
        "key": "/library/metadata",
        "type": "metadata"
      },
      {
        "key": "/library/metadata/matches",
        "type": "match"
      }
    ],
    "Types": [
      {
        "Scheme": [
          {
            "scheme": "tv.plex.agents.custom.tvmaze"
          }
        ],
        "type": 2
      },
      {
        "Scheme": [
          {
            "scheme": "tv.plex.agents.custom.tvmaze"
          }
        ],
        "type": 3
      },
      {
        "Scheme": [
          {
            "scheme": "tv.plex.agents.custom.tvmaze"
          }
        ],
        "type": 4
      }
    ],
    "identifier": "tv.plex.agents.custom.tvmaze",
    "title": "TVmaze",
    "version": "1.0.1"
  }
}
```

Plex's provider API only has two features, `match` and `metadata`. Episode
orders don't need a feature of their own. They're part of the show document,
see below.

Both `/tvmaze` and `/tvmaze/` answer.

### `POST /tvmaze/library/metadata/matches`

Match candidates. Plex posts hints: a title, a filename, sometimes a year,
sometimes a GUID. The provider looks for an id first: one of its own GUIDs,
then an id hint in the name (`{tvmaze-180}`, `{tvdb-78874}`,
`{imdb-tt0303461}`), then a GUID from the library's previous agent
(`com.plexapp.agents.thetvdb://78874`, `tvdb://`, HAMA's `tvdb-` ids,
`imdb://`). TheTVDB and IMDb ids are looked up on TVmaze. It only searches by
title if there isn't one. TVmaze's search takes no year or country, so the
results are put in order here: shows with the title as their name first, then
the one that premiered in the hint's year, then the one from the country in a
`(US)`-style tag, otherwise TVmaze's order.

Plex matches the **show**, then asks for its seasons with
`includeChildren=1`. It doesn't send episode matches.

A season match says which show it belongs to through `parentGuid`. If that's
an id the provider can't read, such as a `plex://` id left by Plex's own
agent, the show is found by searching its title (`parentTitle`), or its folder
name when that's all Plex sent. Only a show with that name counts (or, when no
result has it as its main name, one of its other names on TVmaze, which is how
a Japanese title finds its show). `parentYear`, or a bracketed year in the
title or folder, picks between same-named shows, allowing a year either way,
and a `(US)`-style tag rules out other countries. If that leaves no single
show, the season gets no match rather than a guess. Before 1.0.1 such a season
got no match at all; from 1.0.1 to 1.2.0 it went to the first result. An IMDb
`parentGuid` (`imdb://tt…`) is looked up on TVmaze instead of searched.

If TVmaze doesn't answer while a match is looked up, the answer is a `503`
that Plex retries, never an empty match it would keep.

### `GET /tvmaze/library/metadata/<ratingKey>`

One item. For a show, the response includes a `SeasonType` list of the orders
that show has. For Firefly:

```json
"SeasonType": [
  {"id": "tvmazeAiring", "source": "tvmaze", "tag": "Aired",       "title": "TVmaze (Aired Order)"},
  {"id": "tvmazeAlt1",   "source": "tvmaze", "tag": "DVD Release", "title": "TVmaze (DVD Release)"}
]
```

The show document also carries `Guid` entries for the show's TheTVDB and IMDb
ids (`tvdb://78874`, `imdb://tt0303461`) when TVmaze has them.

When a show is set to one of those orders, Plex adds `episodeOrder` to the
show request, as `episodeOrder=tvmazeAlt1` for TVmaze alternate list 1. With
no order set it leaves the parameter out. These are real requests from Plex
1.43.6, the second for a show whose DVD order was carried over from the
TheTVDB provider:

```
GET /tvmaze/library/metadata/show-180?includeChildren=1&X-Plex-Country=US&X-Plex-Language=en-US&X-Plex-Text-Format=markdown
GET /tvmaze/library/metadata/show-180?episodeOrder=tvdbDvd&includeChildren=1&updating=1&X-Plex-Country=US&X-Plex-Language=en-US&X-Plex-Text-Format=markdown
```

An order set by another provider is read too: any `...Airing` value is aired
order, and a TheTVDB `tvdbDvd` is the show's DVD release list if it has one.
The request above was answered with `season-180-alt1-1`, Serenity first.
Asking for an order the show doesn't have returns no seasons, which is what
Plex's documentation asks for.

Keys:

| Key | Type |
|---|---|
| `show-180` | show |
| `season-180-aired-1` | season 1, in aired order |
| `season-180-alt1-1` | season 1, in alternate list 1 |
| `season-180-aired-0` | specials |
| `ep-13005-alt1` | an episode, numbered for alternate list 1 |

Plex fetches seasons and episodes by key without saying which order it wants,
so the order has to be in the key. A key without one (`season-180-1`,
`ep-13005`) is read as aired order.

Anything that doesn't parse gets a 404 rather than a guess. From the running
instance:

```
season-180         404
ep-                404
nonsense           404
season-180-dvd-1   404
```

GUIDs are `<identifier>://<type>/<ratingKey>`, for example
`tv.plex.agents.custom.tvmaze://show/show-180`.

### `GET /tvmaze/library/metadata/<ratingKey>/children`

Seasons of a show, or episodes of a season. For a show, `episodeOrder` picks
the order. For a season, the order comes from its key. Paged, see below.

Asked for `season-180-alt1-1/children` with a page size of 2, the running
instance answered `size` 2 and `totalSize` 14, starting with Serenity
(`ep-13005-alt1`) as episode 1 and The Train Job (`ep-12995-alt1`) as episode
2. In aired order The Train Job is episode 1.

### `GET /tvmaze/library/metadata/<ratingKey>/grandchildren`

All of a show's episodes across seasons, with specials last. Also paged, and
also takes `episodeOrder`.

### `GET /tvmaze/library/metadata/<ratingKey>/extras`

Always an empty container. TVmaze has no trailers, and leaving the route out
makes Plex log 404s.

### `GET /tvmaze/library/metadata/<ratingKey>/images`

Artwork for a show, season or episode. Plex asks for this even though it isn't
in the manifest, and retries a 404 hard, so it always answers a container,
empty if there's no art. Season posters come from TVmaze's seasons, which
follow aired order, so a season in an alternate order gets none rather than
the wrong one.

For a show, TVmaze's image types map like this:

| TVmaze | Plex type | Plex field |
|---|---|---|
| `poster` | `coverPoster` | Poster |
| `background` | `background` | Background |
| `typography` | not sent | a flat JPG, black text on white, so it would show as a white box in Plex's Logo |
| `banner` | not sent | Plex drops banners from a provider |
| untyped | not sent | could be anything |

TVmaze's main image of each type goes first, then larger before smaller.
Nothing TVmaze has fits Plex's Logo (`clearLogo`, a transparent PNG) or
Square Art (`backgroundSquare`). With `FANART_API_KEY` set, fanart.tv's
posters, backgrounds, logos and square art follow TVmaze's, and an aired-order
season gets fanart.tv's season posters after TVmaze's. See
[Configuration](Configuration#fanarttv-artwork-optional).

## Paging

Plex sends paging as the `X-Plex-Container-Start` and `X-Plex-Container-Size`
query parameters on GETs, and sometimes as headers with the same names. Query
parameters are read first.

```
GET /tvmaze/library/metadata/show-180/extras?X-Plex-Container-Size=50&X-Plex-Container-Start=0
```

Every container reports `totalSize` along with `size` and `offset`, so Plex
knows when to stop.

## Container shape

Two rules that fail silently if you get them wrong:

- A nested container is an **object**, never a bare array:
  `{"size": 3, "Metadata": [...]}`.
- Plex treats an empty `200` as the truth ("this show has no episodes"), and
  the `local://` stubs it then creates are permanent. So when TVmaze can't be
  reached, the answer has to be a **5xx or 404**, never an empty success. The
  provider answers `503` for exactly this reason, and that includes a season
  match whose title search failed.

More in [Plex Provider API Notes](Plex-Provider-API-Notes).

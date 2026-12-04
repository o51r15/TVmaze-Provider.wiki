# Plex Provider API Notes

Field notes on Plex's custom metadata provider API (PMS 1.43.0+), gathered
while building this provider and its siblings, the TheTVDB provider in
particular. The API is barely documented, so most of what follows was learned
from Plex's actual request log rather than from a spec.

Everything here is about the *protocol*, not about TVmaze.

## What a provider can and cannot do

A provider is an HTTP service. Plex fetches a manifest from it, and the
manifest declares `Feature` entries. **Only two feature types exist:**

| Feature | Meaning |
|---|---|
| `match` | Plex posts hints, you return candidates |
| `metadata` | Plex asks for an item by rating key, you return a document |

There's no scanner hook, no agent-preferences mechanism, and no way to add a
general setting to Plex's UI. If you want a behaviour toggle, it lives in your
service's environment, not in Plex.

There is one exception, and it's easy to miss (the TheTVDB provider's 1.0.0
did): **episode orders**. A show document can carry a `SeasonType` list, and
Plex puts its entries in the show's Episode ordering menu. See below.

The identifier **must** start with `tv.plex.agents.custom.` or Plex rejects
the registration outright.

`Types` are numeric: `1` movie, `2` show, `3` season, `4` episode. Declare
every type you serve. A provider that declares only `2` will never be asked
for a season.

## Paging arrives as query parameters

The documented way is the `X-Plex-Container-Start` and
`X-Plex-Container-Size` headers. On GETs, Plex sends the same names as
**query parameters**:

```
/library/metadata/show-180/extras?X-Plex-Container-Size=50&X-Plex-Container-Start=0
```

Read both, query parameters first. A provider that only reads the headers
returns the same slice for every page, and Plex walks through the offsets
getting identical results without complaining.

Plex sometimes sends a size of 0 just to read `totalSize`, so don't turn 0
into 1. Always report `totalSize` so Plex knows where the list ends.

## Nested containers are objects, never arrays

This one fails silently, which is the worst kind.

```json
"Metadata": [{
  "ratingKey": "show-180",
  "Children": {"size": 1, "Metadata": [ ... ]}
}]
```

Not `"Children": [ ... ]`. A bare array is accepted by the HTTP layer and
then ignored, so you get a show with no seasons and no error anywhere.

## Hint keys are inconsistent

A match POST does not have a stable schema. Across observed requests the
title arrives as `title` or `name`; the filename as `filename` or `file`;
the year as `year`, sometimes embedded in the title, sometimes absent. GUIDs
turn up under `guid` and inside a `Guid` array.

So read every plausible key and take the first non-empty one. This provider
keeps explicit lists (`TITLE_KEYS`, `FILE_KEYS`, `YEAR_KEYS`) rather than
reaching for one name and hoping, and reads GUIDs from `guid`, `guids` and
`Guid`.

## What Plex sends about the previous agent

Captured from Plex 1.43.5 with the TheTVDB provider. When a library is
switched from the built-in TheTVDB agent, the match POST carries the old
agent's GUID as a single string in `guid`:

```json
{"type": 2, "title": "Abby's", "year": 2019,
 "guid": "com.plexapp.agents.thetvdb://354020?lang=de", ...}
```

The `?lang=` is the old agent's language, not the library's. Coming from
another custom provider, there's no `guid` at all, only the title, year and
filename.

Show matches never carried a `plex://` GUID in testing. Season matches can:
when the show was matched by Plex's own agent, the season's `parentGuid` is a
`plex://` id, which holds no outside id at all (reported against the TheTVDB
provider as #16). A provider that only trusts ids gets no show for that
season, so fall back to the show's title (`parentTitle`), or its folder name
when that's all there is. Otherwise Plex keeps the whole season as "Episode N"
placeholders that no refresh repairs.

## Language and country arrive with every request

Plex sends the library's language and certification country on every call:
as `X-Plex-Language` and `X-Plex-Country` query parameters on a GET, and as
headers on a match POST. The language can be `de` or `de-DE`, and the
country is two letters (`DE`, `GB`). The language is the library's General
setting; the country is under Advanced.

The TheTVDB provider uses both. This one doesn't, since TVmaze has one version
of each show's text and no age ratings.

Log the raw hint at `DEBUG`. When a show matches wrong, the hint is the only
evidence of what Plex actually asked for.

## Plex never sends an episode match

Type 4 can be declared, but Plex's flow is:

1. match the **show**
2. fetch the show's **seasons** with `includeChildren=1`
3. fetch each season's **episodes**

It never posts a type-4 match. So which episode a file lands on depends
entirely on the numbering you serve for the seasons.

## Episode orders: `SeasonType` and `episodeOrder`

A show document can include a `SeasonType` list:

```json
"SeasonType": [
  {"id": "tvmazeAiring", "source": "tvmaze", "tag": "Aired",       "title": "TVmaze (Aired Order)"},
  {"id": "tvmazeAlt1",   "source": "tvmaze", "tag": "DVD Release", "title": "TVmaze (DVD Release)"}
]
```

Plex lists the `title` values in the show's **Edit → Advanced → Episode
ordering**. `id` has to be plain ASCII. When the user picks one and refreshes,
Plex sends it back on the show request as `episodeOrder`. Plex's metadata docs
call the parameter `episodeOrdering`, but what Plex 1.43.5 and 1.43.6 actually
sent was `episodeOrder`, so read both. A real one from 1.43.6:

```
GET /tvmaze/library/metadata/show-180?episodeOrder=tvdbDvd&includeChildren=1&updating=1&X-Plex-Country=US&X-Plex-Language=en-US&X-Plex-Text-Format=markdown
```

That `tvdbDvd` is a TheTVDB order, left on the show from before the library
switched providers. Plex keeps a show's chosen order through an agent change,
so a provider can be asked for another provider's ids.

Two things that matter:

- **Plex only sends the order on the show request.** It then fetches each
  season by key, with no order attached. So the order has to be in the season
  and episode keys, or the second request has no way to know it.
- **An order the show doesn't have should return no seasons**, per Plex's
  docs. Which means you shouldn't list an order that has no episodes behind
  it, or the user can pick it and get an empty show. TVmaze does have empty
  alternate lists, so check before listing.

Plex stores each show's menu. A change to what a provider lists shows up only
after a Refresh Metadata on that show.

### Where Plex keeps the menu, and whose it uses

Found in Plex 1.43.6's database and confirmed by testing. Each menu entry is
stored as a tag (tag type 322) whose key is the `id` and whose name is the
`title`, linked to the show. Two things follow that a provider can't change:

- **A combined agent takes the menu from its first provider only.** With
  TheTVDB, TVmaze and Plex's own agent combined in one agent, the menu came
  from whichever was first in the list. Moving TVmaze to the top made the
  TVmaze orders appear.
- **A show in more than one library shares one menu.** Copies of a show with
  the same GUID in different libraries share their settings, and the Episode
  ordering menu for any copy is taken from the first one, so a test library
  shows the main library's menu. Deleting and re-adding the second library
  doesn't change it, because it isn't stored there.

## An empty 200 is authoritative, and permanent

If a provider answers a children request with `{"size": 0, "Metadata": []}`,
Plex believes it: this season genuinely has no episodes. It then writes
`local://` stubs for the files it could not place.

Those stubs are **permanent**. A metadata refresh re-reads the provider but
does **not** re-run matching, so once a file is a `local://` stub it stays
one until the item is removed from the library and re-added.

The practical rule: never turn an upstream failure into an empty success.
Return `503` when the upstream is unreachable and `404` when the record
genuinely does not exist. A 5xx makes Plex retry later; an empty 200 makes
Plex commit to a wrong answer forever. A rate limit is an upstream failure
too: a `429` from the upstream is not "no such show".

## A refresh is not a re-match

Worth repeating on its own, because it shapes every recovery procedure:

- **Refresh metadata** re-fetches documents for items already matched.
- **Match / Fix match** re-runs the match step.
- Changing the library's agent does not re-match anything by itself.

So a configuration fix that changes *which* record a file maps to needs a
match, not a refresh. And the only reliable way to clear `local://` stubs is
to remove and re-add the files.

## `/images` is requested but undocumented

Plex asks for `/library/metadata/<key>/images` for shows, seasons and
episodes. It is not in the feature list and not in any documentation found,
but the requests are real, and a 404 is retried hard, eight times per show
in the logs that prompted this note.

Implement it. Likewise `/extras`: return an empty container rather than
letting it 404.

Which image types Plex keeps, as tested on 1.43.6 with the TheTVDB
provider: `coverPoster` fills Poster, `background` Background, `clearLogo`
Logo and `backgroundSquare` Square Art. `banner` is accepted in the response
and then dropped, so there's no point sending it.

The Edit dialog's Poster, Background, Logo and Square Art lists come from the
**primary** provider only. Opening one makes Plex call the primary's `/images`;
an additional provider in the same agent is never asked. All an additional
provider's art can do is fill a slot that's empty, with its first image. So a
separate artwork-only provider can't offer choices; the art has to come from
the primary, which is why fanart.tv is built into this one.

## Rating keys are yours, but constrain them

Plex treats the rating key as an opaque string and round-trips it. It becomes
part of a URL path, so:

- keep it to a safe character set and validate on the way in
- make it parseable without ambiguity: `show-<id>`,
  `season-<id>-<order>-<n>` and `ep-<id>-<order>` here, where the order is
  `aired` or `alt<list id>`
- reject anything that does not parse, rather than guessing. `season-180`
  with no number is not "season 1"; it is a bug upstream of you, and
  answering it hides the bug.

## Concurrency

Plex fans out aggressively during a scan: many parallel requests for the same
show, the same season, the same artwork. Two consequences:

- **Coalesce in-flight work.** Without single-flight, ten parallel requests
  for one show are ten upstream calls, and against a rate-limited API like
  TVmaze's that's how you get `429`s.
- **One process, many threads.** An in-process cache, single-flight and rate
  limiter are per-process, so a second worker is a second cache with its own
  misses and a second limiter that doesn't know about the first. This
  provider runs gunicorn with `--workers 1 --threads 8` deliberately.

The symptom of getting this wrong is a `/health` hit rate that looks fine but
an `upstreamCalls` count that tracks Plex's request count.

## Agents are library-level, orders are per show

The agent is set on the library, and there's no per-show agent override. The
episode order is set per show, and a provider fills that menu through
`SeasonType`.

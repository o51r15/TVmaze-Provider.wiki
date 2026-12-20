# Troubleshooting

Start with `GET /tvmaze/selftest?q=<show>`. It goes through search, the show,
every order it offers and the mapped output, and tells you which step broke.
That's quicker than guessing from Plex's logs.

Then `GET /health` for the settings and cache counters, and
`GET /orders?show=<tvmaze id>` for what one show offers.

## The agent doesn't appear in Plex

Plex only offers agents whose identifier starts with
`tv.plex.agents.custom.`. Check `TVMAZE_IDENTIFIER` if you changed it.

Otherwise, in order:

1. Does `curl http://<host>:8082/tvmaze` return a `MediaProvider` document?
2. Can the **Plex server** reach that URL? A container on a different Docker
   network, or a `localhost` URL entered into Plex while Plex is itself in a
   container, both fail here.
3. Is the PMS version 1.43.0 or newer? Custom providers do not exist before
   that.
4. Add the URL under **Settings → Metadata Agents → Add Provider**, then
   hard-refresh Plex Web (`Ctrl+Shift+R`) before looking in the library's
   agent dropdown. The list is cached in the browser.

## An order is missing from the Episode ordering menu

The menu for a show only lists orders that have episodes. If there's no DVD
release order, TVmaze has no DVD list for that show, or has one with nothing in
it. `/orders?show=<tvmaze id>` shows exactly what the provider sees, and the
show's page on tvmaze.com shows the lists TVmaze has.

If you've set `TVMAZE_FULL_ORDERS_ONLY=true`, lists that are missing released
episodes are hidden as well.

TVmaze has no absolute order, so that one will never appear.

Plex keeps each show's menu, so after anything changes, run Refresh Metadata
on the show before looking again. If the menu shows nothing from TVmaze at
all, check that the library's agent is the one using `/tvmaze` as its primary
provider.

## The Episode ordering menu shows another provider's orders

You open a show's **Edit → Advanced → Episode ordering** and see TheTVDB or
The Movie Database orders instead of TVmaze's, though the library is on the
TVmaze agent. Two Plex behaviours cause this, and neither is the provider's.

If the library uses a combined agent, Plex takes the menu from the first
provider in it. Move TVmaze to the top of the agent's provider list, then run
Refresh Metadata on the show.

If the same show is in another library, every copy shares one menu, taken
from the first copy. A test library will show your main library's menu,
whatever agent the test library uses. Fix the main library's copy, as above,
and refresh it.

The other provider's entries aren't useless meanwhile. This provider reads
them: a TheTVDB aired or DVD order is served as TVmaze's aired order or DVD
release list. Only TheTVDB's absolute order gets nothing, since TVmaze has no
absolute order.

## Episodes lost their metadata after changing the order

The order you picked doesn't include them: TVmaze's version of that list stops
short of the show. Set the show back to Aired Order and refresh it. To stop
incomplete lists being offered at all, set `TVMAZE_FULL_ORDERS_ONLY=true`.

## A show has no seasons after switching from another provider

The show's Episode ordering setting still names the old provider's order. An
aired order and a TheTVDB DVD order carry over, but one TVmaze doesn't have,
such as TheTVDB's absolute order, gets no seasons. The log says so:

```
INFO tvmaze_provider.series: [tvmaze] show 180: order 'tvdbAbsolute' not offered; serving no seasons
```

Open the show, **Edit → Advanced → Episode ordering**, pick one of the TVmaze
orders and run Refresh Metadata.

## Episodes are in the wrong order

Check these in order.

Which order is the show set to? Open the show, **Edit → Advanced → Episode
ordering**. After changing it, run **Refresh Metadata** on the show.

Are your files named for that order? Plex matches files by the `S01E03` in
their names, and a provider can't change that. Files named in aired order,
with the show set to DVD release order, get DVD titles on aired-order files.

Was the show matched to the right show? A refresh doesn't re-match. Use
**Fix Match** if the show itself is wrong.

## Specials don't line up with my files

TVmaze doesn't number specials, so the provider numbers them in season 0 by
air date. Files named from TheTVDB's specials numbering won't match that. Set
`TVMAZE_INCLUDE_SPECIALS=false` to leave specials out, or rename the files to
the provider's numbering, which `GET /tvmaze/library/metadata/season-<id>-aired-0/children`
lists.

## Episodes are missing, or files sit unmatched

If some files landed as `local://` stubs, that happened at match time and a
refresh will not undo it: a refresh re-fetches metadata for already-matched
items and never re-runs matching. The only reliable fix is to remove the
files from the library and re-add them, after the underlying cause is fixed.

Whole seasons of "Episode 1", "Episode 2"… are the commonest case, often in a
library that used Plex's own agent before. Before 1.0.1 a season whose show
came with a `plex://` id, or with only a title, got no match. Update to 1.2.1,
then run **Fix Match** on the show and pick the same show. That matches its
seasons properly, and seasons added later match on their own. The log shows
the fallback working:

```
INFO tvmaze_provider.series: [tvmaze] season match: show 180 found by searching 'Firefly' (no year)
```

For a whole library, `tools/rematch_unmatched.py` (from 1.2.1) finds every show
with placeholder seasons or episodes and re-matches it to the TVmaze show it
already has. Restart Plex Media Server first, run it without `--apply` to see
what it would do, then with `--apply`. With Docker it's in the image:

```
docker exec -e PLEX_TOKEN tvmaze-provider python tools/rematch_unmatched.py --plex http://<plex-ip>:32400
```

Outside the container, pass `--provider http://<provider-ip>:8082/tvmaze` so
it can check a show's title and year before moving it, or set
`TVMAZE_PROVIDER_URL`. Inside the container it reaches the provider at
`http://127.0.0.1:8082/tvmaze` on its own.

A show still on Plex's own `plex://` id is only re-matched when the TVmaze
show its seasons are on has the show's title and a year within one of the
show's. If the provider can't be reached, or the show doesn't look right, it's
listed for Fix Match and left alone. So are shows with nothing matched at all,
or with seasons from different TVmaze shows.

The script reads your Plex token from `PLEX_TOKEN`, so it stays out of your
shell history, and never prints it. Outside Docker it needs Python 3.9 or newer
and nothing outside the standard library. On Windows, set the token in
PowerShell with `$env:PLEX_TOKEN = "<token>"` (in cmd, `set PLEX_TOKEN=<token>`),
then run `python rematch_unmatched.py --plex http://<plex-ip>:32400`.

It only checks TV libraries on the provider's agent, and prints a
`<library>: checking N shows` line for each. If none is on the agent, it lists
your libraries and their agents instead. `--library "TV Shows"` limits it to
one library, and `--agent` is for a provider whose `TVMAZE_IDENTIFIER` you
changed.

Since 1.2.1 a season can also be left unmatched on purpose: when its show is
known only by a title that more than one TVmaze show has (Doctor Who, Scrubs,
The Office) and neither the year Plex sends nor a `(US)`-style tag settles it,
the log says so:

```
INFO tvmaze_provider.series: [tvmaze] season match: no single show named 'Doctor Who' among 10 results; leaving the season unmatched rather than guess
```

Fix Match the show to the right one, or put `{tvmaze-…}` in its folder name.

Other causes worth checking: the provider answered an empty `200` during an
outage (it should answer `503`, so that's a bug worth reporting), or the order
genuinely leaves those episodes out.

## Wrong show matched

A provider cannot influence Plex's scanner, so the reliable fix is an id
hint in the folder name:

```
/TV/Firefly (2002) {tvmaze-180}/
```

`{tvdb-78874}` and `{imdb-tt0303461}` also work, looked up on TVmaze. That
covers Sonarr-managed folders that carry a TheTVDB id. TVmaze can't look up
TMDB ids, so `{tmdb-…}` doesn't help here.

Then **Fix Match** on the show. Set `TVMAZE_LOG_LEVEL=DEBUG` first if you want
to see the hint Plex is actually sending; the title Plex sends is often not
the folder name you expect.

A show whose title has dots in it, like "Marvel's Agents of S.H.I.E.L.D.",
didn't match by title before 1.0.1. Update, then Fix Match.

### A show stays unmatched

From 1.3.0 an automatic match only takes a result the provider is sure of: a
show named like the folder and within a year of its year. Before that, Plex
took whatever came first, so a show TVmaze doesn't have, or one whose folder
name doesn't look like TVmaze's, was matched to some other show and looked
right. Now it stays unmatched. Use **Fix Match**: every result is listed
there with its score, or add an id to the folder name as above. The scores are
on the [Configuration](Configuration#match-scores) page.

A show can also have gone wrong once and come straight back after an Unmatch:
Plex keeps an item's ids and sends them with the next match. From 1.3.0 an id
that arrives with the item is only used when the show fits it, so Unmatch and
Fix Match now stick.

### Seasons on a different show with the same name

From 1.0.1 to 1.2.0, a season whose show Plex knew only by title (a `plex://`
id from Plex's own agent) went to the first TVmaze search result when no
result had the exact name, and the year Plex sends with the season was never
read. A remake or reboot with the same name could get the season, and its
episodes then took that show's titles: tested against TVmaze, the 1994 *Magic
Knight Rayearth* went to the 2026 series and the 1963 *Doctor Who* to the 2005
one. 1.2.1 fixes this, but updating doesn't undo a wrong match: use **Fix
Match** on the show. The log names every season matched by title
(`season match: show … found by searching`), which helps find them.

Titles with a country tag, like "Shameless (US)" or "House of Cards (US)",
found nothing at all before 1.2.1: TVmaze's search answers nothing with the
tag in it. Update, then Fix Match.

### Coming from another agent

Switching a library from Plex's built-in TheTVDB agent, HAMA or the TheTVDB
provider shouldn't move a show to a different show where the old agent left a
TheTVDB or IMDb id: Plex sends that id with each match, and the provider looks
it up on TVmaze before searching by title. If shows do get matched by title,
check the DEBUG log for a `guid` in the match hints. Coming from another custom
provider, Plex didn't send one in testing, so those shows are matched by title
like a new library. HAMA's AniDB ids aren't usable here, only its `tvdb-` ones.

## TVmaze is rate limiting

TVmaze allows at least 20 calls every 10 seconds from one IP address. The
provider paces itself to stay under that, and if a `429` comes back anyway, it
waits and tries again. You'll see it in the log:

```
INFO tvmaze_provider.tvmaze: shows/180/episodes -> 429; waiting 2.0s
```

and in `/health` as `rateLimited`. A few during a big first scan are harmless.
If it keeps happening, something else on the same IP address is probably
calling TVmaze too; lower `TVMAZE_RATE_LIMIT` to leave it room.

## The API is being hit too hard

Read `/health`:

```json
"cache": {"hits": 32, "misses": 38, "hitRate": 0.457, "upstreamCalls": 19}
```

`upstreamCalls` is the number that matters. A healthy scan has it far below
Plex's request count. Right after a restart the cache is empty, so judge it
after a while.

If `upstreamCalls` tracks Plex's request count instead, look for more than one
worker (an in-process cache is per-process, so run `--workers 1 --threads 8`),
a container that keeps restarting (the cache is in memory and starts empty),
or TTLs set very low.

`coalesced` counts requests that waited on an in-flight call instead of
making their own; during a scan it should be non-zero.

## The credentials were rejected

```
ERROR tvmaze_provider.tvmaze: TVmaze rejected TVMAZE_API_USER/TVMAZE_API_KEY; continuing without them
```

Nothing is broken: the provider carries on with the public API, which doesn't
need them. Check the username and key on TVmaze, or remove both from your
`.env`.

## Everything 503s

TVmaze is unreachable from the container, or kept answering `429` until the
retries ran out. `/tvmaze/selftest` shows which step fails, and the log says
why.

The 503 is intentional. See
[Plex Provider API Notes](Plex-Provider-API-Notes) for why an empty success
would be much worse. Plex retries a 5xx; it commits permanently to an empty
200.

Transport failures, `5xx` and `429` are not negative-cached, so recovery is
immediate once TVmaze answers again.

## `exec format error` on ARM

The image you pulled has no ARM build. Images are built for `linux/arm64`
from 1.0.1 on, so `:latest` works on a Raspberry Pi 4 or 5 and other ARM64
machines. `:1.0.0` is amd64 only. 32-bit ARM (`armv7`, older Pis or a 32-bit
OS) isn't built.

## Logs

```
docker logs -f tvmaze-provider
```

`TVMAZE_LOG_LEVEL=DEBUG` logs every request Plex sends, including match hints
and the `episodeOrder` it asked for. That's what you want for a matching or
ordering problem, and far too noisy for anything else. Credentials are never
logged at any level.

## Reporting a bug

Include the output of `/health`, `/tvmaze/selftest?q=<show>` and
`/orders?show=<tvmaze id>` (none of them contain credentials), the Plex
version, the episode order the show is set to, and for a matching problem,
the DEBUG line showing the hint Plex sent.

If the problem is the data itself (a wrong title, a missing episode, an
alternate list in the wrong order), that's fixed on [TVmaze](https://www.tvmaze.com).

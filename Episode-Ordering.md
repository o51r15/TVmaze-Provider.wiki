# Episode Ordering

If you came for DVD order, or any order other than the one a show aired in,
this is the page.

## Where the orders come from

TVmaze keeps every show in aired order. Some shows also have **alternate
lists**: the same episodes in another order, such as the DVD release, or the
order a show premiered in on a particular network or streaming service. Each
list is a separate record on TVmaze with its own id, edited there like the
rest of TVmaze's data.

The orders a show offers in Plex are its aired order plus its alternate lists.
TVmaze has no absolute order, so if you need one continuous run of episode
numbers for anime, this isn't the provider for it.

## How it works

Every show the provider returns includes a `SeasonType` list: the orders that
show has. This is real output for Firefly:

```json
"SeasonType": [
  {"id": "tvmazeAiring", "source": "tvmaze", "tag": "Aired",       "title": "TVmaze (Aired Order)"},
  {"id": "tvmazeAlt1",   "source": "tvmaze", "tag": "DVD Release", "title": "TVmaze (DVD Release)"}
]
```

Plex shows the `title` values under the show's **Edit → Advanced → Episode
ordering**. When you pick one and refresh, Plex asks for the show again with
the order's `id` attached, as `episodeOrder=tvmazeAlt1`. The number is TVmaze's
id for that alternate list.

After that, Plex fetches seasons and episodes by key alone, with no order
attached. So the order goes into the keys: `season-180-alt1-1`,
`ep-13005-alt1`.

If no order is chosen, the provider serves aired order.

### Only orders that apply are listed

The menu for a show lists only the orders that have episodes. Most shows have
just aired order. TVmaze sometimes has an alternate list with nothing in it,
and that's never offered.

Some lists stop short of the show. Those are listed by default, and if you
pick one, the episodes it's missing come up without metadata. Set
`TVMAZE_FULL_ORDERS_ONLY=true` to only list orders that include every episode
released so far, not counting specials. `/orders?show=<tvmaze id>` shows what a
show offers, with episode counts, before you change anything in Plex.

## The kinds of list

TVmaze marks what each alternate list is. The provider names it after that, and
for most kinds adds the network, streaming service or language the list
belongs to:

| TVmaze marks it as | Name in Plex |
|---|---|
| DVD release | TVmaze (DVD Release) |
| Verbatim order | TVmaze (Verbatim Order) |
| Country premiere | TVmaze (Country Premiere (BBC One)) |
| Streaming premiere | TVmaze (Streaming Premiere (Netflix)) |
| Broadcast premiere | TVmaze (Broadcast Premiere (FOX)) |
| Language premiere | TVmaze (Language Premiere (Japanese)) |
| Nothing | TVmaze (Alternate Order) |

The names in brackets are examples; each list carries its own. If a show has
two lists that would get the same name, the second one gets its TVmaze list id
added so they can be told apart.

## Firefly

Fox broadcast the pilot after every other episode it aired, so Firefly is a
good test. On TVmaze:

| Episode ordering | Season 1 starts with | Episodes |
|---|---|---|
| TVmaze (Aired Order) | The Train Job | 14 in season 1 |
| TVmaze (DVD Release) | Serenity | 14 in season 1 |

Serenity is 1x11 in aired order and 1x1 in DVD order. TVmaze has no specials
for Firefly, so there's no season 0.

## Specials

TVmaze gives specials no episode number. When `TVMAZE_INCLUDE_SPECIALS` is on
(the default), the provider puts them in season 0 and numbers them itself,
earliest air date first. Recaps, previews and the other specials TVmaze marks
as insignificant are left out unless `TVMAZE_INSIGNIFICANT_SPECIALS` is on.

An alternate list can include specials too. Those go in season 0 of that order,
numbered the same way.

Because the numbering is this provider's own, it may not match your season 0
files, particularly ones named from TheTVDB's numbering. If that gets in the
way, turn specials off.

## Your files still decide which episode is which

Plex matches files by the season and episode numbers in their names, and no
provider can change that. If your files are named in aired order and you
switch the show to DVD order, `S01E01` becomes Serenity, so the DVD title
lands on the file that's actually The Train Job. Name the files for the order
you pick.

## Season posters and details

TVmaze's seasons belong to aired order: each has a poster, a summary, a
premiere date and sometimes a name of its own ("Book One: Water"). In aired
order each season gets all of them. In an alternate order the seasons can be
split differently, so they get none rather than another season's poster or
summary: Plex shows the show's poster, and the season is called "Season 1".

## Orders set by another provider

A library switched from another provider keeps each show's Episode ordering
setting, which names that provider's order. The provider reads them where it
can. Any aired order (`tvdbAiring`, `tmdbAiring`) is served as aired order. A
TheTVDB DVD order (`tvdbDvd`) is served as the show's TVmaze DVD release list,
if it has one. Anything else, such as TheTVDB's absolute order, isn't an order
TVmaze has, and following Plex's docs the show then gets no seasons until you
pick one of the TVmaze orders and refresh.

## Combined agents and shows in two libraries

If the library's agent combines several providers, Plex builds the Episode
ordering menu from the first one only, so put TVmaze first if you want its
orders. And a show that's in more than one library has one menu shared by all
its copies, taken from the first. If the menu lists another provider's orders,
[Troubleshooting](Troubleshooting#the-episode-ordering-menu-shows-another-providers-orders)
has the fix.

## Switching an existing library

Changing a library's agent isn't free. Plex's own migration note says
existing shows aren't changed until you refresh, that a refresh can visibly
change a lot of metadata (locked fields are kept), and that you can switch
back.

It doesn't say what happens to watch state, view counts, collections or
playlists. Try it on a test library before converting one you care about.

Coming from Plex's built-in TheTVDB agent, HAMA or the TheTVDB provider, shows
keep the same show where the old agent left a TheTVDB or IMDb id: Plex sends
that id with each match and TVmaze looks the show up by it.

Also, **a refresh never re-matches.** Items that failed to match are stored as
`local://` stubs and stay that way. Only a new scan of a file Plex hasn't
seen, or a manual **Fix Match**, creates a new match.

# tvmaze-provider

A Plex metadata provider for TVmaze, including the DVD release and other
alternate episode orders TVmaze keeps for a show. No API key needed.

The [README](https://github.com/o51r15/TVmaze-Provider) covers installation,
Plex setup and upgrading. These pages are the reference.

- **[Configuration](Configuration)**: every environment variable, its default
  and why it's there
- **[Endpoints](Endpoints)**: the HTTP side, with real sample output
- **[Episode Ordering](Episode-Ordering)**: how TVmaze's alternate lists get
  into Plex's Episode ordering menu, and how specials are numbered
- **[Plex Provider API Notes](Plex-Provider-API-Notes)**: undocumented
  behaviour in Plex's provider API, mostly found by having things break
- **[Troubleshooting](Troubleshooting)**: start here when nothing matches

## The short version

There's one provider, at `/tvmaze`. Each show tells Plex which orders it has
on TVmaze: aired order, plus any alternate list TVmaze keeps for it, such as a
DVD release order. Plex lists them under the show's **Edit → Advanced →
Episode ordering**, and you pick one per show.

TVmaze's public API is open, so there's no key to get. Premium members can
add theirs, but nothing needs it. See [Configuration](Configuration).

From 1.1.0, a fanart.tv API key adds fanart.tv's posters, backgrounds, logos
and square art to TVmaze's, so Plex can offer them under the show's Edit.
It's optional. See [Configuration](Configuration#fanarttv-artwork-optional).

From 1.2.0, shows play their theme music, crew appear under Writer, Director
and Producer, seasons carry their summary and premiere date, and each
episode's guest stars, writers and directors can be filled in too. See
[Configuration](Configuration#metadata-shaping).

From 1.2.1, seasons get their own posters in Plex, seasons matched by title
no longer land on a different show with the same name, and titles like
"Shameless (US)" match. Theme music is off by default, because Plex's theme
library now refuses outside requests. See
[Troubleshooting](Troubleshooting#seasons-on-a-different-show-with-the-same-name).

It runs in Docker, on x86-64 and, from 1.0.1, ARM64, and from 1.2.0 as a
Windows exe attached to each release.

## Coming from another agent

Libraries switched over from Plex's built-in TheTVDB agent, from HAMA, or from
the [TheTVDB provider](https://github.com/o51r15/TheTVDB-Provider) keep their
matches where the old agent left a TheTVDB or IMDb id: TVmaze looks the show
up by that id instead of searching by title. Shows without one are matched by
title. [Troubleshooting](Troubleshooting#coming-from-another-agent) has the
details.

## Data

Show and episode data comes from [TVmaze](https://www.tvmaze.com) under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Wrong titles,
missing episodes and alternate lists are fixed on TVmaze itself, which anyone
can edit. The optional artwork comes from [fanart.tv](https://fanart.tv/) and
its contributors.

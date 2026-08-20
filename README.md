# Interteno

A native Plex client for iPhone, CarPlay and Apple Watch — built in SwiftUI with the
Liquid Glass design language.

**[interteno.com](https://interteno.com)** · [Discord](https://discord.gg/eVjTwPbjvg) ·
[Privacy](https://interteno.com/privacy.html) ·
[Join the TestFlight beta](https://testflight.apple.com/join/4dQa8bMH)

> **This repository is Interteno's issue tracker.** It holds no source code — the app
> itself is closed-source. It exists so bug reports and feature requests have a public,
> searchable home where we can actually talk them through.

Interteno is an independent project and is not affiliated with, endorsed by, or sponsored
by Plex, Inc.

---

## Reporting a bug

**[→ Open a bug report](https://github.com/Sproglet/Interteno/issues/new?template=bug.yml)**

Before you do, two things that make a report far quicker to act on:

- **Try demo mode.** The sign-in screen offers "Explore the demo library", which runs the
  whole app against built-in sample content with no server involved. Whether the problem
  survives that one step usually tells me immediately whether it's a bug in the app or in
  how it's talking to your server.
- **Have your versions handy.** `Settings ▸ About ▸ Version` gives the app version and
  build. Your Plex Media Server's version and connection type (Local, Remote or Relay)
  are shown in Settings underneath your server's name.

> [!WARNING]
> **Never paste your Plex token, your server's address, or your account email into an
> issue.** This tracker is public and indexed by search engines, and a Plex token grants
> full access to your library. If a detail like that is genuinely needed, email
> **support@losprog.com** and reference the issue number instead.

## Requesting a feature

**[→ Open a feature request](https://github.com/Sproglet/Interteno/issues/new?template=feature.yml)**

Describing the situation is more useful than describing the solution — what you're trying
to get done and what makes it awkward today. There's often a better fix than the one
either of us reached for first.

## Questions, ideas and everything else

**[Discord](https://discord.gg/eVjTwPbjvg)** is the quickest way to get a reply, and the
best place if you're not sure whether what you're seeing is a bug yet. Confirmed bugs
still get filed here as issues, so they can be searched and closed when fixed rather than
scrolling away in chat.

[Discussions](https://github.com/Sproglet/Interteno/discussions) works too, if you'd
rather keep it on GitHub.

Anything involving your account, your server's address, or payment should go to
**support@losprog.com** rather than a public issue or a public chat.

> [!WARNING]
> This applies on Discord as well: never paste your Plex token or `plex.direct` hostname
> into chat. Messages containing them are blocked automatically, but don't rely on that.

---

## What Interteno does

It's one app covering ground that usually takes three — library browsing and video, a
full music player, and a server dashboard.

**Video** — home hubs, continue watching, detail pages with cast and extras, collections,
filters and sorting. Native `AVPlayerViewController` playback with chapter and subtitle
support, intro and credits auto-skip, and an Up Next card that rolls into the next episode.

**Music** — a gapless AVAudioEngine player with true sample-accurate splicing, optional
crossfade, a 10-band EQ with presets, sleep timer, lock-screen and background audio, and
Sonic Radio built from any track. Now Playing carries 27 visualiser styles tinted from the
artwork's own palette, with a full-screen immersive mode.

**Dashboard** — live sessions with playback decisions and transcode detail, bandwidth and
CPU charts, server activities, playback history, and stream-stopping on servers you own.

**Offline** — downloads for films, episodes and albums, plus a persistent music cache, so
your library keeps working with no connection at all.

**Beyond the phone** — CarPlay audio with genre, mood and style stations; an Apple Watch
app that streams or plays synced tracks on its own; and home-screen widgets for recently
played music.

The website has [screenshots and the full feature list](https://interteno.com).

## Requirements

- iPhone running **iOS 26 or later**
- A Plex Media Server — or none at all, if you just want to try demo mode

## Status

Currently **0.9**, in TestFlight beta, heading for a 1.0 App Store release. iPad support
is in progress. The [roadmap and version history](https://interteno.com) live on the site.

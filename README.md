<div align="center">

# Rebel IPTV

**Self-hosted IPTV server for live TV and sports**

[![Docker Pulls](https://img.shields.io/docker/pulls/rebeliptv/iptv?style=for-the-badge&color=2496ED)](https://hub.docker.com/r/rebeliptv/iptv)
[![Docker Image Size](https://img.shields.io/docker/image-size/rebeliptv/iptv/latest?style=for-the-badge&color=1D63ED)](https://hub.docker.com/r/rebeliptv/iptv)
[![GitHub Release](https://img.shields.io/github/v/release/rebeliptv/iptv?style=for-the-badge&color=22C55E)](https://github.com/rebeliptv/iptv/releases/latest)
[![License](https://img.shields.io/badge/license-proprietary-8B5CF6?style=for-the-badge)](LICENSE)
[![Website](https://img.shields.io/badge/website-rebeliptv.com-FF6B35?style=for-the-badge)](https://www.rebeliptv.com)
[![Sponsor](https://img.shields.io/badge/sponsor-%E2%9D%A4-EA4AAA?style=for-the-badge)](https://github.com/sponsors/rebeliptv)

Live TV channels and the day's games in one playlist and guide, streamed through your own server<br>
to **Jellyfin**, **Emby**, **Plex** and any app that takes an M3U playlist and an XMLTV guide.

**🌐 New here? The [setup guide at rebeliptv.com](https://www.rebeliptv.com) walks you through it, step by step.**

![The dashboard](screenshots/dashboard.png)

[Features](#features) · [Quick start](#quick-start) · [Connect your apps](#connect-your-apps) · [Live sports](#live-sports) · [Sharing your server](#sharing-your-server) · [Updating](#updating) · [Configuration](#configuration) · [Reference](#reference) · [Troubleshooting](#troubleshooting)

</div>

---

## Features

**Channels and guide**

- **480+ channels** from the US, Canada, the UK and Australia, with logos, in categories such as Sports, News, Local, Kids and Movies.
- **A full guide** with descriptions, episode numbers, ratings and artwork. It reads two sets of listings, so a channel's schedule carries on when one stops updating.
- **Your home market's ABC, CBS, NBC and FOX**, live and in the guide, and Canada's and Australia's main networks too. See [Local stations](#local-stations).
- **Your lineup, your way**: pick your countries, add, remove and reorder channels, put them in groups of your own and number them from where you like. See [Your lineup](#your-lineup).
- **Bring your own**: add your own M3U playlists and your own XMLTV guide, and play a channel of yours in place of one of ours.

**Live sports**

- **Games, fight cards and races** with live scores, on the Sports page and in your playlist and guide. See [Live sports](#live-sports).
- **A channel for your favourite team**, and **league channels** that never change, so Plex keeps your games.
- **A page for every game**: the scoreboard, the player, what's happening now, the stats and the story of the game, and the preview before it starts. Fight cards and F1 weekends get pages of their own.
- **No spoilers**: scores, plays and stats are held back to match your video.
- **Sports only**, if games are all you want.

**Watching**

- **A built-in player** with a timeline you can skip through, a **LIVE** button, closed captions, picture-in-picture and fullscreen. Leave its page and it plays on in a small picture while you browse.
- **Multiview**: up to four channels or games at once, starting with the one you're watching, sized to your screen, as a grid or one large picture beside the rest, and full screen for a TV.
- **Streams that keep going**: a buffer rides out hiccups, a failing source is swapped for a working one without stopping the stream, and your apps show a card instead of freezing while a channel connects or comes back.
- **Works with your apps**: Jellyfin, Emby and Plex set themselves up, your server answers as an HDHomeRun tuner, and any app that takes an M3U playlist and an XMLTV guide works.

**Your server**

- **A dashboard** with how your server is doing, who's watching what, the games live and coming up, and the day's watch time.
- **Share it** with family and friends, each with their own sign-in, key, channels and stream limit. See [Sharing your server](#sharing-your-server).
- **Easy to look after**: a guided setup, one-click updates, a restart button, and backup and restore.
- **Made for every screen**: 19 languages, light and dark, and a phone layout with a tab bar.
- **A small image** for amd64 and arm64, with no operating system inside to keep patched.

<table>
<tr>
<td width="33%" valign="top" align="center"><b>Channels</b><br><img src="screenshots/channels.png" alt="Channels"></td>
<td width="33%" valign="top" align="center"><b>Guide</b><br><img src="screenshots/guide.png" alt="Guide"></td>
<td width="33%" valign="top" align="center"><b>A channel</b><br><img src="screenshots/channel-detail.png" alt="A channel"></td>
</tr>
<tr>
<td width="33%" valign="top" align="center"><b>Sports</b><br><img src="screenshots/sports.png" alt="Sports"></td>
<td width="33%" valign="top" align="center"><b>A game</b><br><img src="screenshots/event-detail.png" alt="A game"></td>
<td width="33%" valign="top" align="center"><b>Settings</b><br><img src="screenshots/settings.png" alt="Settings"></td>
</tr>
</table>

## Quick start

**1. Start your server.** Save this as `docker-compose.yml`, then run `docker compose up -d`:

```yaml
services:
    iptv:
        image: rebeliptv/iptv:latest
        container_name: iptv
        hostname: iptv          # lets clients on this compose network reach us by name
        ports:
            - "8080:8080"
        # All environment variables are OPTIONAL — the defaults work out of
        # the box. Uncomment any you need (see Configuration below):
        # environment:
        #     TZ: "America/New_York"   # set to YOUR timezone, e.g. Europe/London, America/Chicago, Etc/UTC
        #     HEADLESS: "true"         # no browser on this box — see Headless mode below
        volumes:
            - iptv-data:/app/data
            - /var/run/docker.sock:/var/run/docker.sock   # enables in-app updates (see Updating)
        stop_grace_period: 30s
        restart: unless-stopped

volumes:
    iptv-data:
```

**2. Open the dashboard** at `http://<server-ip>:8080`. A short setup wizard asks where your channels come from, which local stations, countries and sports you want (or take the recommended settings), and who can use your server.

**3. Connect your media server.** The wizard's last step lists the Jellyfin, Emby and Plex it finds on this computer and your network, and sets up the one you pick from its key. For anything else, see [Connect your apps](#connect-your-apps).

> [!NOTE]
> The `docker.sock` line lets your server update itself from the dashboard. It also gives the container control of Docker on your host. If you'd rather not allow that, remove the line and [update from the command line](#updating) instead.

<details>
<summary><strong>Using <code>docker run</code> instead</strong></summary>

```bash
docker run -d \
  --name iptv \
  -p 8080:8080 \
  -v iptv-data:/app/data \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --restart unless-stopped \
  rebeliptv/iptv:latest

# Environment variables are optional (defaults work). Add -e flags as needed, e.g.:
#   -e TZ=America/New_York   (set to YOUR timezone — e.g. Europe/London, Etc/UTC)
```

</details>

No browser on the box? See [Headless mode](#headless-mode).

## Connect your apps

### Connecting your media server

Your server can set up Jellyfin, Emby or Plex for you. Under **Settings → Players → Media servers**, choose **Connect Jellyfin, Emby or Plex**, then give it your media server's address and a key from there:

| Media server | The key to give it | What your server sets up there |
|---|---|---|
| **Jellyfin** | An API key, from **Dashboard → API Keys** | An M3U tuner and your guide, with the recommended tuner settings |
| **Emby** | An API key, from **Settings → Advanced → API Keys** | An M3U tuner and your guide. Live TV needs **Emby Premiere** |
| **Plex** | Your X-Plex-Token (Plex's help article "Finding an authentication token" shows where) | Your server's HDHomeRun tuner and a DVR with your guide, paired in about two minutes. Live TV needs **Plex Pass** |

A tuner and guide you added by hand are taken over in place, so your favourites and recordings stay. From then on, the guide there refreshes as soon as your server's does, instead of up to a day later.

### Any other app

Give it your playlist and guide, or add your server as an HDHomeRun tuner. **Settings → Players** shows these addresses ready to copy, with setup steps for apps such as Channels DVR.

| | Address |
|---|---|
| Playlist (M3U) | `http://<server-ip>:8080/playlist?key=YOUR_KEY` |
| Guide (XMLTV) | `http://<server-ip>:8080/epg?key=YOUR_KEY` |
| Guide (gzip) | `http://<server-ip>:8080/epg.gz?key=YOUR_KEY` |
| HDHomeRun tuner | `<server-ip>:8080` |

Leave out `?key=YOUR_KEY` unless you've set an API key under **Settings → Security**. If your server requires accounts, `YOUR_KEY` is each person's own key, on their own page. Is your media server a container on the same Docker network? The container-hostname switch in **Settings → Players** gives you addresses like `http://iptv:8080/playlist`.

> [!IMPORTANT]
> The HDHomeRun tuner can't be protected by your API key: the protocol has no place for one, so anything that can reach your server can read your channel lineup. Use it on a network you trust. With accounts on, it answers only the media servers connected under **Settings → Players → Media servers**.

<details>
<summary><strong>Set up Jellyfin by hand</strong></summary>

1. **Dashboard → Live TV → Tuner Devices → Add**: choose **M3U Tuner** and enter your playlist address.
2. On the same page, **TV Guide Data Providers → Add → XMLTV**: enter your guide address. Jellyfin doesn't read the guide from the playlist.
3. Save, then refresh guide data.

Recommended tuner settings:

- **Auto-loop live streams: off.** With it on, Jellyfin transcodes every channel instead of playing it, and the transcode falls behind and freezes the picture. With it off, pick the channel again after your server restarts or updates.
- **Allow stream sharing: on.**
- **Allow fMP4 transcoding container: off.**
- **Read input at native frame rate: off**, or channels take longer to start.
- **Ignore DTS: on** (optional): it lets the tuner ride over small timing hiccups in a live feed.

Jellyfin can also add your server as an **HDHomeRun** tuner at `<server-ip>:8080`, and the stream is the same. The M3U route is suggested because your API key protects it.

</details>

<details>
<summary><strong>Set up Plex by hand</strong></summary>

Plex's Live TV takes only HDHomeRun tuners, and needs **Plex Pass**. Check that **Act as an HDHomeRun tuner** is on in **Settings → Players** (it is by default).

1. **Settings → Live TV & DVR → Set up Plex DVR**.
2. Your server doesn't announce itself on your network, so click **Don't see your HDHomeRun?** and enter `<server-ip>:8080`.
3. Skip the postal-code / antenna lineup step.
4. Choose **Have an XMLTV guide?** and enter your guide address.
5. Check the channel mapping Plex proposes (channels match by number and name), then save.

</details>

<details>
<summary><strong>Set up Emby by hand</strong></summary>

Emby's Live TV needs **Emby Premiere**. Under **Live TV → Add tuner**, choose **M3U Tuner** with your playlist address, or **HDHomeRun** with `<server-ip>:8080`. Then add your guide address as an **XMLTV** guide source.

</details>

### Simultaneous streams

**Settings → Streaming → Simultaneous streams** is how many channels your server plays at once: **4** by default, from 1 to 32. It counts every app, the dashboard included, but several devices on the same channel count as one. Your own custom playlists don't count.

A channel past the limit shows a **stream limit reached** card, then starts by itself as soon as another channel stops. Keep it within what your sources allow: set too high, a channel can fail with nothing to explain why; too low, and you meet the card sooner than you need to.

When every connection for a channel is in use, it shows **This channel is busy** instead. That isn't your limit, so stopping a stream won't help: it comes on by itself as soon as it can play.

## Live sports

Games, fight cards and races share the **Sports** page in start order, and join your playlist and guide. These leagues have live games:

| League | Sport | League | Sport |
|---|---|---|---|
| **NFL** | American football | **NCAAF** | College football |
| **NBA** | Basketball | **NCAAB** | College basketball |
| **NHL** | Ice hockey | **MLS** | Soccer (US) |
| **MLB** | Baseball | **CFL** | Canadian football |

Other leagues will be added over time. To ask for one, [open a feature request](https://github.com/rebeliptv/iptv/issues/new/choose).

### Games in your playlist and guide

Each game gets a channel of its own, numbered from **5000** in kickoff order the first time its day is published, and keeps that number all day. It joins your playlist as soon as a stream is found, usually well before kickoff, and plays until its postgame is over.

In your guide, each game has a 30-minute pregame, the game and a 30-minute postgame. A game that runs long stays on until it's final, then gets its 30 minutes. Before the pregame, the guide shows **Upcoming:** and the game.

Once a game is final and its postgame is over, its channel says **Game over** and stops, and a team's channel moves on to that team's next game. A game's own broadcast can end sooner than that.

<details>
<summary>How long each game is listed</summary>

| Event | Pregame | Game | Postgame |
|---|---|---|---|
| NFL, college football | 30 min | 4 hrs | 30 min |
| MLB | 30 min | 3.5 hrs | 30 min |
| NHL, MLS, CFL | 30 min | 3 hrs | 30 min |
| NBA, college basketball | 30 min | 2.5 hrs | 30 min |
| Fight card | 30 min | 6 hrs (from the first bout) | 30 min |
| Race | 30 min | 2.5–4 hrs | 30 min |

</details>

### League channels

Plex remembers the channels it found when you set it up, so with a channel per game it loses track of your games from one day to the next. Turn on **League channels** under **Settings → Sports** and each league you follow gets a fixed set of channels instead, such as NHL 1 to NHL 16, with each day's games placed on them in kickoff order. Plex pairs them once.

- Each league has a block of 100 numbers from 5000, in the order of your leagues under **Settings → Sports**. A game that fits on none of its league's channels gets a channel of its own from 8000.
- **Pack games onto fewer channels** puts a later game on a channel an earlier game has finished with. Two games share a channel only when the first one's postgame is over before the second one's pregame starts.
- Rescan the tuner in your app after you turn league channels on or move a league. Jellyfin changes a channel's logo when it refreshes its guide, once a day unless you set **Refresh Guide** under Scheduled Tasks to every hour.

### Favourite team channels

Pick a team under **Settings → Sports → Favourite teams** and it gets a channel of its own, numbered from **4000** in the order you drag your teams into. Whenever the team plays, home or away, the channel carries the game. The rest of the time it says when they're next on, and it switches to the game by itself when it starts. It needs live sports on (**Settings → Sports → Show sports events**).

## Sharing your server

Choose who can use your server in the setup wizard's **Who can use it** step, or later under **Settings → Security**:

- **Open** (the default): anyone who can reach your server can open the dashboard and watch. An optional API key protects your playlist, guide and streams.
- **Accounts**: everyone signs in, and each person has their own API key for their apps. When you switch, your API key becomes your own, so the players you've set up keep working. A server that already had a dashboard sign-in keeps working as it does until you choose.

### Setting up an API key

On an open server, go to **Settings → Security**, click **Generate a key**, and add `?key=YOUR_KEY` to your playlist and guide addresses. Your playlist puts the key on every stream address in it, so a player that loads your playlist again needs nothing more, and a media server you've connected needs nothing at all. Without a key, your playlist, guide and streams are open to anyone on your network.

### Accounts

With accounts on, **Settings → People** is where you share your server, with a page for each person:

- **Invite** family and friends with a link or a QR code. It works once, for 7 days, and they pick their own password.
- **Choose** each person's channels by group, how many streams they watch at once and when their access ends, or pause them. Each change saves as you make it. Past their limit, their app shows a **Stream limit** card.
- **See who's watching now**, and stop a stream: their app shows a card saying so rather than freezing.
- **Look back** over the last 30 days: how much each person watched each day and the channels they watched most, or everyone's hours together, with a CSV to export.

Each person opens on a dashboard of their own, with their games, channels and streams. Their own page, behind their name in the top bar, has their key and their playlist and guide addresses, with a QR code to scan. They don't see Settings.

Under **Settings → Security**, admins can turn on **two-step sign-in** with an authenticator app, choose how long a sign-in lasts, and sign everyone out.

**Skip sign-in at home**, also under **Settings → Security**, opens the dashboard on your home network without a sign-in, as **household**, a viewer it adds when you turn it on (choose what they watch in People), or as another person you pick. Anyone coming in through a tunnel or reverse proxy, such as Cloudflare Tunnel, still signs in, and **Admins sign in at home too** keeps Settings behind a sign-in at home as well. Your apps keep using their keys. On Docker Desktop for Mac or Windows, also turn on **Go by the address in the browser**, unless your router forwards a port to your server.

Each media server you've connected gets a key of its own and its own stream limit, and shows as itself in Watching now. The HDHomeRun tuner then answers only those media servers, so [connect](#connecting-your-media-server) a Plex you set up by hand.

**Locked out?** Set `RESET_AUTH=true` and restart: every account is deleted and your server opens again. Remove it afterwards.

## Updating

**From the dashboard:** when a new version is out, an **Update now** button appears on the Dashboard and in **Settings → System**. Click it and your server updates and restarts itself, with your data kept. It needs the `docker.sock` mount from the [Quick start](#quick-start) and the `:latest` image.

**From the command line:**

```bash
docker pull rebeliptv/iptv:latest
docker compose up -d
```

Your data lives in the `iptv-data` volume, so nothing is lost. On an image pinned to a version, such as `:1.5.9`, change the tag in your compose file and run `docker compose up -d`.

> [!WARNING]
> `docker restart` is **not** an update. It starts the same container on the same old image. `docker compose up -d` is what swaps in the new one.

A server too far out of date to run shows a page saying so at its usual address, with **Update now** and the commands to run. Left alone for half an hour, it updates itself.

### Headless mode

No browser on the box, such as a NAS, a Kodi box or a server you only reach over SSH? Set `HEADLESS: "true"`. Your server then installs new versions by itself, waiting until nothing is streaming, and skips the setup wizard, so a fresh install starts building your playlist straight away. It needs the `docker.sock` mount and the `:latest` image; without them, its log says how to update by hand.

### Restarting the server

**Settings → System → Restart the server** restarts your server on the same version, with nothing deleted. Anyone watching is cut off for a second or two, and the dashboard reconnects by itself. It works on any setup and any image tag.

## Configuration

Every setting below is optional: the defaults work.

| Variable | Default | What it does |
|---|---|---|
| `TZ` | `Etc/UTC` | Your time zone. It also picks your home market, whose stations ABC, CBS, NBC and FOX play, until you choose one under **Settings → Channels → Local stations → Home market** |
| `CRON_SCHEDULE` | `30 * * * *` | When the hourly refresh runs (cron), in your `TZ`. Each server starts its refresh up to 20 minutes after it, so servers don't all refresh at once |
| `HEADLESS` | `false` | For boxes with no browser. See [Headless mode](#headless-mode) |
| `PORT` | `8080` | The port your server listens on |
| `HOST` | `0.0.0.0` | The address your server listens on |
| `TRUSTED_PROXIES` | *(none)* | Only behind a reverse proxy. See [Reverse proxy](#reverse-proxy) |
| `RESET_AUTH` | `false` | Locked out? Set to `true` and restart: every account is deleted, including the people you share your server with, and your server opens again. Remove it afterwards: while it's set, accounts are cleared at every start |

Sports, leagues and where your channels come from are dashboard settings, not environment variables.

<details>
<summary><code>CRON_SCHEDULE</code> examples</summary>

| Schedule | Meaning |
|---|---|
| `30 * * * *` | Every hour at the 30-minute mark (the default) |
| `*/30 * * * *` | Every 30 minutes |
| `0 */3 * * *` | Every 3 hours |
| `0 0 * * *` | Once a day at midnight, in your `TZ` |

</details>

### Reverse proxy

Your server builds the addresses in your playlist and guide from the `Host` header your proxy passes on, and makes them `https` when the proxy sends `X-Forwarded-Proto: https`, so make sure your proxy forwards the original `Host`, as both examples below do.

Set `TRUSTED_PROXIES` to your proxy's address, or a comma-separated list of addresses or CIDR ranges, so your server knows which `X-Forwarded-For` headers to believe:

```yaml
environment:
    - TRUSTED_PROXIES=172.16.0.0/12
```

Unset, it trusts no proxy, which is the safe default: otherwise anyone could fake that header, for instance to get around the dashboard's limit on sign-in attempts. Everything works without it; only the visitor addresses in your logs and that limit are affected.

<details>
<summary>Nginx and Traefik examples</summary>

**Nginx**

```nginx
location / {
    proxy_pass http://127.0.0.1:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

**Traefik**

```yaml
labels:
    - "traefik.enable=true"
    - "traefik.http.routers.iptv.rule=Host(`iptv.example.com`)"
    - "traefik.http.services.iptv.loadbalancer.server.port=8080"
```

</details>

## Reference

### Where things are in Settings

| Section | What's there |
|---|---|
| **Overview** | How your server is doing, anything that needs you, a manual refresh, and your instance ID |
| **Channels** | Your countries and their order, your lineup, numbering and grouping, and your home market |
| **Sports** | Sports on or off, sports only, league channels, the order of your leagues, score timing and favourite teams |
| **Sources** | Where your channels come from, your own playlists and your own guide |
| **Players** | Your playlist and guide addresses, media servers, setup steps for your app, and the HDHomeRun tuner |
| **People** | With accounts: a page for each person you share your server with, who's watching now, and 30 days of watching |
| **Streaming** | Extra buffer, the stream stats panel, and simultaneous streams |
| **Security** | Open or accounts, the API key, and with accounts skipping the sign-in at home, two-step sign-in and how long a sign-in lasts |
| **System** | Your version and updates, the dashboard's language, backup and restore, restart, and purge and rescrape |

The search box at the top of Settings finds any setting.

### Channel numbers

Your channels are numbered **1, 2, 3** in your lineup's order, your home market's networks first. A channel you take out gives up its number and the channels after it move up; one that's only offline keeps its number.

| Numbers | What |
|---|---|
| 1–3999 | Your channels, in your lineup's order |
| 4000–4199 | [Favourite team channels](#favourite-team-channels) |
| 5000+ | Live games, or [league channels](#league-channels) when they're on |
| 10000+ | [Custom M3U sources](#custom-m3u-sources), a range for each |

Under **Settings → Channels → Numbering**:

- **Channel number offset** adds the same amount to every number in your playlist, guide and HDHomeRun tuner, to keep clear of another tuner's channels: with an offset of 100, channel 1 becomes 101.
- **Sports first** lists your team channels, league channels and games ahead of your other channels in apps that sort by number, such as Plex, Jellyfin and Emby. The sports keep their numbers and everything else moves up by 10000: your channels start at 10001 and your custom sources at 20000.
- **Group channels** is **None**, **By country** (your countries in the order you've put them in) or **My own groups**, such as Locals, News or Sports. A group you give a starting number keeps its numbers when a group above it changes.

Rescan the tuner in your app after changing your numbers.

### Your lineup

**Settings → Channels → Manage lineup** shows your lineup beside every channel on offer. Drag channels across to add them, drag one or type its number to move it, and drag it back to take it out; tick several to move them together. **Arrange** sorts your lineup A to Z, by category or by country, and **Undo** takes back your last change. Nothing changes until you press **Save**; then your playlist, guide and media servers all update at once.

Once you've changed your lineup, a channel newly on offer waits in **All channels**, marked **New**, until you add it. **Settings → Channels → Countries** picks which countries' channels you carry, in the order you drag them into.

### Local stations

ABC, CBS, NBC and FOX play your home market's local station, live and in the guide, and lead your lineup from channel 1. Your market comes from your time zone (Eastern → New York, Central → Chicago, Mountain → Denver, Pacific → Los Angeles, Alaska → Anchorage, Hawaii → Honolulu, an Australian time zone → an Australian city), or choose it under **Settings → Channels → Local stations → Home market**, from 44 US cities, 17 Canadian and 5 Australian. A market outside the US leads with its own country's main networks, and the other countries' main networks leave your lineup.

The networks only ever play your market's station: when it has no working feed, the channel says so rather than switching you to another city's. Choose **None** to number your own local stations instead. CW, PBS and ION have no local option and stay on their national feeds.

Local stations are named by call sign, market and network, such as **KABC Los Angeles CA (ABC)**, so you can find one in your player by its city or network.

### Custom M3U sources

Add your own playlists under **Settings → Sources**: by URL, as an uploaded file, or as a file in your data folder (see [Your data and backups](#your-data-and-backups)). Their channels join your playlist and guide, numbered from 10000.

- **Choose channels** keeps just the channels you want, one at a time or a whole group at once. A group you turn off keeps the channels your provider adds to it later off too.
- **Play yours in place of ours**: in **Choose channels**, a channel's **⇄** button picks one of our channels for it to replace. Ours keeps its number, name, logo and guide and plays yours, in your playlist, your tuner and the dashboard. While yours isn't playing, it waits for it rather than switch back to ours. **Stop replacing** brings ours back.
- **Each source has a guide**: the one its playlist links, an **EPG URL**, an uploaded XMLTV file (plain or gzipped), or a file from your data folder. Listings are matched by `tvg-id`, or by name when the ids don't line up.
- Edit a source's URL or replace its file without losing its channel numbers. Turn on **Validate** to have each stream checked and the offline ones marked.
- A source can't point back at your own server.

### Your own guide

**Settings → Sources → Your own guide** takes an XMLTV guide of your own, at a URL or as a file in your `custom-epg` folder. Its listings replace your server's on every channel it lists, and your server's guide fills any time it leaves empty. Give each channel the id your playlist gives it: its `tvg-id`, such as `us-espn`.

It loads again with every guide refresh, and at once when you press **Load now**. If a load fails, the last good copy stays in use and the panel says why. Games, league and team channels and your custom sources keep their own listings.

### Hosted feeds

By default your server finds its own streams. Under **Settings → Sources → Feed source**, **Use Rebel IPTV playlist** has it pull ready-made channels, games and guide from Rebel IPTV instead, so it runs no scraping of its own, and sources that are blocked where you live no longer matter. Your lineup, channel numbers and app setups stay the same either way, and the switch takes effect straight away.

### Stream buffering

A channel starts in your apps once your server holds 15 seconds of it, so a hiccup shorter than that never reaches your screen. A longer one shows a *Reconnecting* card until the buffer is full again.

If your channels still freeze for a second or two, add seconds with **Extra buffer** under **Settings → Streaming**. Each second you add puts every stream a second further behind live, and can make channels slower to start. Leave it at **0** for the closest thing to live.

### Your data and backups

Everything your server keeps lives in the `/app/data` volume, which survives restarts and updates. Keep the whole folder together when you back it up or move your server, so your instance ID stays the same, and give each server a data folder of its own: a second server started on a folder another one uses waits for that one to stop.

- **Your own files**: put a playlist in its `custom-m3u` folder, or an XMLTV guide in its `custom-epg` folder, then choose **From your data folder** when you add a source. A file there is read again on every refresh. While `/app/data` is a Docker volume, as in the Quick start, nothing outside the container can write into it: mount a folder from your server at `/app/data/custom-m3u` or `/app/data/custom-epg` instead. The dashboard shows the line to add.
- **Backup**: **Settings → System → Backup** saves your lineup, settings, sports picks, custom playlists and own guide in one file. **Restore from a backup** shows what the file would change, part by part, so you can put everything back after a reinstall or copy just your lineup to a second server. A backup holds no sign-ins or keys, so connect your media servers again afterwards. The setup wizard's first page can restore one too.
- **Purge and rescrape** (**Settings → System**) deletes what your server has gathered, the streams, listings, games and saved show images, and gathers it all again. Your lineup, settings, custom playlists and own guide stay.

### Watching on a TV

The dashboard's player has no Cast button: browsers only offer casting on `https` pages, and your dashboard is plain `http://` on your network. Cast the tab yourself instead (Chrome's **⋮ → Cast**, or AirPlay mirroring on a Mac), or better, watch in Jellyfin, Plex or Emby, which cast from their own apps. To watch several at once, cast Multiview in full screen (**F**).

## Troubleshooting

- **A channel freezes in Jellyfin.** Turn off **Auto-loop live streams** on its tuner. With it on, Jellyfin transcodes every channel and falls behind.
- **No guide in Jellyfin.** Add your guide address under **TV Guide Data Providers** as **XMLTV**: Jellyfin doesn't read it from the playlist.
- **Plex can't find the tuner.** Your server doesn't announce itself on your network: click **Don't see your HDHomeRun?** and enter `<server-ip>:8080`.
- **Still on the old version after updating.** `docker restart` starts the same old image: run `docker compose up -d` after `docker pull`.
- **Channels freeze for a second or two.** Add **Extra buffer** under **Settings → Streaming**.
- **A "stream limit reached" card.** You're playing as many channels as your [simultaneous streams](#simultaneous-streams) allow. It starts by itself when another channel stops.
- **A "This channel is busy" card.** Every connection for that channel is in use right now, so stopping your own streams won't help. It comes on by itself as soon as it can play, or pick another channel.
- **Some sources are blocked where you live.** Switch to [hosted feeds](#hosted-feeds).
- **Locked out of the dashboard.** Set `RESET_AUTH=true`, restart, then remove it. Every account is deleted.
- **No shell in the container's console.** The image carries only the server. Read its log with `docker logs iptv`.

## Help and support

Found a bug, or missing a channel? [Open an issue](https://github.com/rebeliptv/iptv/issues/new/choose) with one of the templates: **Bug Report**, **Feature Request** or **Channel Request**.

### Sponsors

Rebel IPTV is **100% community funded**.

Sponsoring is entirely optional. There is no paid tier, nothing is locked behind it, and nothing changes for you if you never do. If you find it useful and would like to help cover the work that goes into it, you can do that through [GitHub Sponsors](https://github.com/sponsors/rebeliptv).

Anyone who sponsors is listed on the **Sponsors** panel at the foot of your own dashboard, as a thank-you. Sponsors who choose to stay private on GitHub are never listed anywhere.

## License

Proprietary -- free for personal, non-commercial use. See [LICENSE](LICENSE) for details.

**Forking this repository is a violation of the license.** This software may only be used in its published binary/container form. Forking, copying, or otherwise reproducing this repository creates an unauthorized derivative work, and all forks are subject to takedown.

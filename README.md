# NVATV

A calm, modern IPTV player for Android TV and Google TV, with a glass look and a remote-friendly design.
Bring your own provider: NVATV does not include any channels or content.

> The pictures below are illustrations of the screens, not real screenshots.

![Home](images/home.png)

## What it can do
- **Live TV** with groups, favorites, history, a small preview and a full-screen player with a clear info bar.
- **TV Guide** with reminders and catch-up for past programs (if your provider supports it).
- **Pause and rewind live TV** (time-shift).
- **Movies and TV Shows** that load in the background and open instantly, with resume and next episode.
- **Multi-view**: two channels at once, with sound on the one you choose.
- **Search** across channels, movies and shows.
- **Channel management and parental PIN**: hide, rename and lock groups.
- **Your look**: accent colors, wallpapers and four player bar styles.
- **Updates inside the app**: the app tells you when a new version is here.

![Channels](images/channels.png)
![Full-screen player](images/player.png)
![TV Guide](images/guide.png)
![Movies](images/movies.png)
![Multi-view](images/multiview.png)
![Settings](images/settings.png)

## Install
1. Download the latest `NVATV-vX.Y.Z.apk` from the [Releases](../../releases) page.
2. Put it on your TV: with a sideloading app such as *Downloader*, or with `adb connect <tv-ip>:5555` and `adb install -r NVATV-vX.Y.Z.apk`.
   (On the Chromecast with Google TV: Settings > System > About, tap "Android TV OS build" 7 times, then enable USB or network debugging in Developer options.)
3. Open NVATV and add your provider (Xtream Codes, M3U link, or set it up from your phone with the QR code).

## Update
From version 0.4.0 on, open **Settings > App updates > Check for updates**. If a new version is available you see what is new and can
install it. Android asks once to allow NVATV to install apps. Updates keep your providers and settings.

## Good to know
- Reminders only work while the app is open.
- Multi-view needs a provider that allows two connections at once; the app tells you when it does not.
- Catch-up and time-shift depend on what your provider offers.

## Legal
NVATV is a player only. You are responsible for the content you watch and for having the right to use your provider.

# Athena Podcasts

A minimalist Android podcast player: subscribe to RSS feeds (public or paid/private), download new episodes automatically in the background, and play them with play/pause, back 10 s and forward 30 s. No streaming. Monochrome look shared with [Athena Launcher](https://github.com/Larmen/athena-launcher). Android 16 and 17 only. MIT licensed.

Development is spec-driven: start with [CLAUDE.md](CLAUDE.md) and `specs/001-podcasts-core/`.

## Screenshots

<table>
<tr>
<td align="center"><img src="docs/screenshots/podcasts.png" width="200" alt="Subscriptions"><br>Subscriptions</td>
<td align="center"><img src="docs/screenshots/episodes.png" width="200" alt="Episodes of a podcast"><br>Episodes of a podcast</td>
<td align="center"><img src="docs/screenshots/player.png" width="200" alt="Player"><br>Player</td>
<td align="center"><img src="docs/screenshots/queue.png" width="200" alt="Queue"><br>Queue</td>
</tr>
</table>

## Name
The app is called **Athena Podcasts**. Its Android application id is `com.anderslarm.athenapodcasts` (the source packages are still `se.anders.athenapodcaster`). Installs of the older `se.anders.athenapodcaster` build are a different app: export your settings first.

## Status
Phases 1–4 built: shared theme and settings, feeds (private feed addresses are stored encrypted), episode lists, OPML, automatic and manual downloads, periodic refresh, and playback with play/pause, back 10 s and forward 30 s. Cover art for shows and episodes (grayscale by default), and theme, typeface and text size that follow Athena Launcher. (see `specs/001-podcasts-core/tasks.md`).

## Installing and signing
Debug builds made on this Mac are all signed with the same key (`~/.android/debug.keystore`), which is what lets Athena Launcher and Athena Podcasts share theme settings (the launcher's provider only answers apps with the same signature). Install both from this Mac:

```bash
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Install the launcher first (it defines the permission), then this app. For a release build, create one keystore and sign **both** apps with it, otherwise they stop recognising each other and this app falls back to its own appearance settings:

```bash
keytool -genkeypair -v -keystore athena-release.jks -alias athena -keyalg RSA -keysize 4096 -validity 10000
```

Keep the keystore and its passwords out of the repository (`*.jks` is already ignored). A manual test list is in `docs/manual-qa.md`.

## Queue
Every downloaded, unplayed episode has an **Add to queue** button. **Queue (n)** on the podcast list opens the queue, where each entry has Play now, Remove, Move up and Move down, and Clear queue empties it. When an episode ends, the next queued one starts by itself and leaves the queue; with an empty queue playback stops. Tapping Play on an episode plays it now and keeps the queue.

## Android Auto
Athena Podcasts shows up in Android Auto as a media app with one flat list: every downloaded episode of every podcast, newest first (at most 50). Tap one to play; play/pause, back 10 s and forward 30 s are on the player screen, and steering-wheel or handlebar media keys do the same. Nothing is streamed, so it works without mobile data.

The car's own **Queue** button shows what is playing and what is next, and you can jump to an entry there. The queue itself (adding, removing, reordering, clearing) is managed on the phone only.

Because the app is sideloaded, Android Auto hides it until you allow unknown sources: on the phone open Android Auto settings, tap **Version** ten times to enable developer mode, open the three-dot menu → **Developer settings**, and turn on **Unknown sources**. Reconnect to the car or mount afterwards.

## Building

Requirements: a JDK 17+ (Android Studio's bundled JDK works) and the Android 17 (API 37) SDK platform plus build-tools.

```bash
export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"
echo "sdk.dir=$HOME/Library/Android/sdk" > local.properties   # gitignored
./gradlew assembleDebug testDebugUnitTest lintDebug
```

## Sharing appearance with Athena Launcher
Theme, typeface and text size can follow the launcher's settings. Both apps must be signed with the same key (see plan §3.7).

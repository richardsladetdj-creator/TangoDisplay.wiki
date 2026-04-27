# Player

The **Player** tab lets you choose which music player TangoDisplay listens to. Apple Music is the default; Swinsian and Embrace are also supported for live track updates.

![Player Source — choose Music.app, Swinsian, or Embrace as your music player](https://raw.githubusercontent.com/richardsladetdj-creator/TangoDisplay/main/docs/screenshots/player-settings.png)

---

## Player Source

| Option | Description |
|---|---|
| **Music.app** | Default. Listens for Music.app notifications in real time, with 2-second AppleScript polling as a fallback. Full playlist lookahead and tanda counting are supported. |
| **Swinsian** | Listens for Swinsian push notifications in real time — no polling delay. See limitations below. |
| **Embrace** | Listens for Embrace notifications and polls via AppleScript. Full playlist lookahead and tanda counting are supported — full parity with Music.app as of v1.5.0. |

Changes take effect immediately — no restart required.

---

## Music.app

Music.app is the default player source and provides the full TangoDisplay feature set:

- Track information updated in real time via system notifications (`com.apple.Music.playerInfo`), with 2-second AppleScript polling as a fallback
- "Coming Up" next-tanda preview shown during cortinas, using playlist lookahead
- Tanda position read directly from the playlist (e.g. Track 2 of 4)
- Requires the **Automation › Music** permission (macOS will prompt on first launch)

Music.app must be running and playing from a named playlist.

---

## Swinsian

Swinsian delivers track updates in real time via push notifications. No Automation permission is required.

#### Limitations

Swinsian has no playlist API, so features that depend on reading ahead in the playlist are unavailable:

| Feature | Music.app | Swinsian | Embrace |
|---|---|---|---|
| Live track display | ✅ | ✅ | ✅ |
| Cortina detection | ✅ | ✅ | ✅ |
| Tanda counting | From playlist | From track history | From playlist |
| Tanda totals (e.g. Track 2 of **4**) | ✅ | Estimated | ✅ |
| Next-track look-ahead | ✅ | ❌ | ✅ |
| "Coming Up" preview during cortinas | ✅ | ❌ | ✅ |

During a cortina, TangoDisplay cannot show the upcoming tanda's genre or artist when Swinsian is selected.

For a full comparison of player support, see [Support for other players](Support-for-other-players).

---

## Embrace

Embrace delivers track updates via a hybrid approach: real-time push notifications trigger immediate polls, with a 2-second fallback polling timer for reliability.

As of v1.5.0, Embrace supports **full setlist enumeration** via AppleScript — TangoDisplay reads the complete setlist from Embrace and uses it for all the same features as Music.app.

| Feature | Music.app | Embrace |
|---|---|---|
| Live track display | ✅ | ✅ |
| Cortina detection | ✅ | ✅ |
| Tanda counting | From playlist | From playlist |
| Tanda totals (e.g. Track 2 of **4**) | ✅ | ✅ |
| Next-track look-ahead | ✅ | ✅ |
| "Coming Up" preview during cortinas | ✅ | ✅ |

For a full comparison of player support, see [Support for other players](Support-for-other-players).

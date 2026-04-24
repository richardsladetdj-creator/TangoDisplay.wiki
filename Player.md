# Player

The **Player** tab lets you choose which music player TangoDisplay listens to. Apple Music is the default; Swinsian and Embrace are also supported for live track updates.

![Player Source — choose Music.app, Swinsian, or Embrace as your music player](https://raw.githubusercontent.com/richardsladetdj-creator/TangoDisplay/main/docs/screenshots/player-source.png)

---

## Player Source

| Option | Description |
|---|---|
| **Music.app** | Default. Polls Music.app every 2 seconds via AppleScript. Full playlist lookahead and tanda counting are supported. |
| **Swinsian** | Listens for Swinsian push notifications in real time — no polling delay. See limitations below. |
| **Embrace** | Listens for Embrace notifications and polls via AppleScript. Next-track look-ahead supported. See notes below. |

Changes take effect immediately — no restart required.

---

## Music.app

Music.app is the default player source and provides the full TangoDisplay feature set:

- Track information updated every 2 seconds via AppleScript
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
| Tanda counting | From playlist | From track history | From track history |
| Next-track look-ahead | ✅ | ❌ | ✅ via AppleScript |
| "Coming Up" preview during cortinas | ✅ | ❌ | ✅ |

During a cortina, TangoDisplay cannot show the upcoming tanda's genre or artist when Swinsian is selected.

For a full comparison of player support, see [Support for other players](Support-for-other-players).

---

## Embrace

Embrace delivers track updates via a hybrid approach: real-time push notifications trigger immediate polls, with a 2-second fallback polling timer for reliability.

As of v1.4.0, Embrace also supports **next-track look-ahead** — TangoDisplay reads the next track in the Embrace queue via AppleScript and uses it to show the "Coming Up" upcoming tanda preview during cortinas.

#### Notes

Embrace has no setlist API, so full playlist enumeration is unavailable — tanda totals (e.g. Track 2 of **4**) are estimated from track history rather than read directly from the playlist. Next-track look-ahead and the "Coming Up" preview are supported.

| Feature | Music.app | Embrace |
|---|---|---|
| Live track display | ✅ | ✅ |
| Cortina detection | ✅ | ✅ |
| Tanda counting | From playlist | From track history |
| Tanda totals (e.g. Track 2 of **4**) | ✅ | Estimated |
| Next-track look-ahead | ✅ | ✅ via AppleScript |
| "Coming Up" preview during cortinas | ✅ | ✅ |

For a full comparison of player support, see [Support for other players](Support-for-other-players).

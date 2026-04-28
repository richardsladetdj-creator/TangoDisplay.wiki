# Support for Other Players

TangoDisplay natively supports **Music.app**, **Swinsian**, and **Embrace**. You can switch between them in **Settings › Player**.

For other players listed here, assessments are based on published AppleScript dictionaries and developer documentation only. **These have not been tested with TangoDisplay.**

---

## How TangoDisplay reads music data

For Music.app, TangoDisplay polls every 2 seconds via AppleScript, querying:

| Data | Used for |
|---|---|
| Track name & artist | Now Playing display |
| Genre | Cortina detection |
| Track identifier | Detecting track changes |
| Playlist track list | Cortina look-ahead and tanda counting |

For Swinsian, TangoDisplay listens for real-time push notifications instead of polling. It also reads the next track from Swinsian's playback queue via AppleScript, enabling the "Coming Up" cortina preview.

For Embrace, TangoDisplay uses a hybrid strategy: it listens for real-time push notifications and polls via AppleScript, with a watchdog timer for reliability. The full setlist is enumerated via AppleScript for complete playlist look-ahead and tanda counting.

**Genre is the most critical property.** Without it, TangoDisplay cannot distinguish tango tracks from cortinas, so the core milonga display features will not function correctly.

---

## Players

### iTunes (macOS Mojave and earlier)

> **Likely: Full compatibility**

iTunes is the predecessor to Music.app and uses an identical AppleScript dictionary — it is effectively the same application under a different name. TangoDisplay should work without modification on older macOS versions that still have iTunes installed.

| Feature | Expected |
|---|---|
| Now Playing display | ✅ |
| Cortina detection | ✅ |
| Cortina look-ahead | ✅ |
| Track change detection | ✅ |

*Note: iTunes is no longer available on macOS Catalina (10.15) and later.*

---

### Swinsian

> **Supported — select in Settings › Player**

[Swinsian](https://swinsian.com) is natively supported as of v1.1.0. TangoDisplay listens for Swinsian's push notifications in real time — no polling delay. As of v2.0.0, TangoDisplay also reads the next track from Swinsian's playback queue via AppleScript, enabling the "Coming Up" cortina preview.

To use Swinsian, open **Settings › Player** and select **Swinsian**.

#### What works

- Live track display — artist, title, genre update instantly as tracks change
- Cortina detection — uses the same genre-based rules as Music.app
- Track counter — shows position within the current tanda (e.g. Track 2)
- **"Coming Up" preview during cortinas** — next tanda's genre and artist shown (as of v2.0.0)

#### Limitations

Swinsian exposes the next track in its playback queue, but not the full playlist, so some features remain unavailable:

| Feature | Music.app | Swinsian |
|---|---|---|
| Live track display | ✅ | ✅ |
| Cortina detection | ✅ | ✅ |
| Track counter | From playlist | From track history |
| Tanda totals (e.g. Track 2 of **4**) | ✅ | ❌ Not available |
| "Coming Up" preview during cortinas | ✅ | ✅ (as of v2.0.0) |

The tanda total (e.g. "of 4") is unavailable for Swinsian because Swinsian's queue only starts at the current track — there is no backward context to determine how many tracks have already played in the current tanda.

---

### Embrace

> **Supported — select in Settings › Player**

[Embrace](https://www.ricciadams.com/projects/embrace) is natively supported as of v1.2.0, with full Music.app parity achieved in v1.5.0.

TangoDisplay listens for Embrace's real-time push notifications and polls via AppleScript for reliability. As of v1.5.0, TangoDisplay enumerates the **full setlist** from Embrace via AppleScript — the same data path used for Music.app — enabling complete tanda counting and look-ahead.

To use Embrace, open **Settings › Player** and select **Embrace**.

#### What works

- Live track display — artist, title, genre update in real time
- Cortina detection — uses the same genre-based rules as Music.app
- Tanda counting — read directly from the playlist (e.g. Track 2 of 4)
- Tanda totals — accurate from the full setlist
- **"Coming Up" preview during cortinas** — next tanda's genre and artist shown, correctly scanning forward past any queued cortinas

| Feature | Music.app | Embrace |
|---|---|---|
| Live track display | ✅ | ✅ |
| Cortina detection | ✅ | ✅ |
| Tanda counting | From playlist | From playlist |
| Tanda totals (e.g. Track 2 of **4**) | ✅ | ✅ |
| Playlist look-ahead | ✅ | ✅ |
| "Coming Up" preview during cortinas | ✅ | ✅ |

---

### Vox

> **Partial compatibility only**

[Vox](https://vox.rocks) has a basic AppleScript dictionary covering player state, current track, name, and artist. However, genre does not appear to be exposed via AppleScript, and there is no access to playlist contents.

Without genre, TangoDisplay's cortina detection will not function. Now Playing information (track name and artist) would display correctly.

| Feature | Expected |
|---|---|
| Now Playing display | ✅ |
| Cortina detection | ❌ Genre not available |
| Cortina look-ahead | ❌ No playlist access |
| Track change detection | ❌ No track identifier |

---

### Spotify

> **Partial compatibility only**

Spotify has an AppleScript dictionary, but it is limited and has a history of being broken across updates. Track name and artist are available; **genre is not part of Spotify's AppleScript dictionary** and cannot be retrieved.

Additionally, Spotify does not expose playlist track lists via AppleScript. As a streaming service, it is also unlikely that users would have tango music tagged with genre metadata in the way TangoDisplay requires.

| Feature | Expected |
|---|---|
| Now Playing display | ✅ |
| Cortina detection | ❌ Genre not available |
| Cortina look-ahead | ❌ No playlist access |
| Track change detection | ❌ No compatible track identifier |

---

### VirtualDJ

> **Not supported** (current version)

VirtualDJ does not have an AppleScript dictionary. It uses its own internal scripting language (VDJScript) and, in VirtualDJ 2023 and later with a Pro licence, exposes an HTTP API that can return track name, artist, and genre.

TangoDisplay does not currently support HTTP-based player communication. Supporting VirtualDJ would require a new integration layer separate from the existing AppleScript bridge.

---

### Mixxx

> **Not supported**

Mixxx has no AppleScript dictionary and no HTTP API on macOS. OSC support is a long-standing open feature request that has not been implemented. There is no reliable path for TangoDisplay to read track data from Mixxx.

---

### Doppler, Clementine, Cog, and others

> **Not supported**

These players have minimal or no AppleScript scripting support on macOS and are not viable targets for TangoDisplay integration.

---

## Summary

| Player | Now Playing | Cortina detection | Look-ahead | Notes |
|---|---|---|---|---|
| Music.app | ✅ | ✅ | ✅ | Fully supported |
| Swinsian | ✅ | ✅ | ✅ | Supported — look-ahead via queue (no tanda totals) |
| iTunes (legacy) | ✅ | ✅ | ✅ | Likely full — untested |
| Embrace | ✅ | ✅ | ✅ | Fully supported — full parity with Music.app |
| Vox | ✅ | ❌ | ❌ | Now Playing only |
| Spotify | ✅ | ❌ | ❌ | Now Playing only |
| VirtualDJ | — | — | — | Not supported |
| Mixxx | — | — | — | Not supported |
| Others | — | — | — | Not supported |

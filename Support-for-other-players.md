# Support for Other Players

TangoDisplay is designed and tested exclusively with **Apple Music.app** on macOS. It uses AppleScript to read track information from the active music player.

The players listed here have been investigated for compatibility based on their documented scripting interfaces. **None of these have been tested with TangoDisplay.** Assessments are based on published AppleScript dictionaries and developer documentation only. Results may vary.

---

## How TangoDisplay reads music data

TangoDisplay polls the active music player every 2 seconds via AppleScript, querying:

| Data | Used for |
|---|---|
| Track name & artist | Now Playing display |
| Genre | Cortina detection |
| Track identifier | Detecting track changes |
| Playlist track list | Cortina look-ahead |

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

> **Likely: Near-full compatibility**

[Swinsian](https://swinsian.com) is a well-regarded iTunes replacement for macOS with a large, actively maintained AppleScript dictionary that closely mirrors that of iTunes/Music.app. It is designed for users with large local music libraries — exactly the audience TangoDisplay serves.

Genre, artist, track name, player state, and playlist enumeration are all documented as available. The track identifier uses a UUID format rather than Music.app's `persistent ID`, which may require a minor internal adaptation for track-change detection.

| Feature | Expected |
|---|---|
| Now Playing display | ✅ |
| Cortina detection | ✅ Genre available |
| Cortina look-ahead | ✅ Playlist enumeration available |
| Track change detection | ⚠️ UUID format differs from Music.app |

---

### Embrace

> **Possibly: Partial to full compatibility — unverified**

[Embrace](https://www.ricciadams.com/projects/embrace) is a macOS DJ application built specifically for milonga and social dance events. It has documented AppleScript support for querying the current track and set list, and reads standard track metadata including artist and track name.

**Genre availability via AppleScript is unconfirmed.** Embrace reads genre from embedded file metadata internally, but whether this is exposed through its AppleScript dictionary has not been verified. If genre is accessible, Embrace would likely be highly compatible — the audience and use case are a near-perfect match for TangoDisplay.

| Feature | Expected |
|---|---|
| Now Playing display | ✅ Likely |
| Cortina detection | ❓ Depends on genre being in AppleScript dictionary |
| Cortina look-ahead | ✅ Set list access documented |
| Track change detection | ❓ Track identifier availability unconfirmed |

*To verify: open Embrace in macOS Script Editor (`Window → Library`), add Embrace, and inspect its scripting dictionary for genre and track identifier properties.*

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
| iTunes (legacy) | ✅ | ✅ | ✅ | Likely full — untested |
| Swinsian | ✅ | ✅ | ✅ | Likely near-full — untested |
| Embrace | ✅ | ❓ | ✅ | Promising — genre unverified |
| Vox | ✅ | ❌ | ❌ | Now Playing only |
| Spotify | ✅ | ❌ | ❌ | Now Playing only |
| VirtualDJ | — | — | — | Not supported |
| Mixxx | — | — | — | Not supported |
| Others | — | — | — | Not supported |

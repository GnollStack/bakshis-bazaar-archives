# The Sound of Silence changelog

**Unreleased** lists changes that haven't shipped yet.

## Unreleased

## [14.16.1] - 2026-12-18

### Added

- New tracks can start at a volume chosen for each playlist (New Tracks Start At) or at 100% for the whole world (Add New Tracks at Full Volume).
- Independent marks tracks that ignore Playlist Volume.
- `api.volume` (`getTrack`, `setTrack`, `getPlaylist`, `setPlaylist`, `describe`) and `api.duck` (`hold`, `release`, `state`) for macros and other modules, with the hooks `the-sound-of-silence.volumeChanged` and `the-sound-of-silence.duckChanged`.

### Changed

- Verified compatibility with Foundry VTT 14.371.
- Currently Playing shows one volume slider per playlist by default for GMs. Players can expand Track Volume as needed. Choose Always Visible (Classic) under Track Volume Display to keep both sliders side by side where available.
- Players see shared music once in Currently Playing. Playlists they own stay in the directory.
- The info icons explain who hears a change. Scroll over Track or Playlist Volume in 5-point steps, drag for finer control or type a percentage. Owners can reset tracks to the starting level for new tracks.
- Playlist Volume now scales the mix without rewriting the saved levels of individual tracks. This replaces Volume Normalization. Normalized playlists convert automatically when idle. The playlist slider keeps its position and tracks that followed normalization move to 100%. Tracks raised manually above the old level can sound quieter because track volume is capped at 100%. Back up your world before updating. If you later disable the module, lower the saved track levels first because Foundry will no longer apply the playlist reduction.
- A volume change made by the GM now ramps on players' clients instead of jumping.
- Playlist Volume takes effect immediately, including during a fade or crossfade.
- Override Playlist Volume in a sound's settings is now Ignore Playlist Volume.
- Stop now fades out with the Fade-Out Curve Type setting, like every other fade-out. With the default Logarithmic curve the music drops away sooner than before; choose Linear for the old, even fade.
- `updatePlaylistConfig()` still accepts `normalizedVolume` and `volumeNormalizationEnabled`; the first now sets Playlist Volume and the second is ignored.

### Fixed

- A manual skip after a GM handoff could stop the incoming track while it loaded. Recovery now ignores the previous GM's transition for that pair.
- The popped-out playlist timer and progress bar stay in sync with the sidebar. Light theme playback labels are easier to read.
- Volume sliders on Soundscape cards are full width.
- Stopping a playlist in the middle of a crossfade fades out the same way for the GM and the players. Players used to lose the music up to 3 seconds earlier.
- Pausing a track, and closing a sound's settings while a loop preview plays, no longer cut the sound with a click.

### Removed

- The Personal Audio Mix and its Use Personal Audio Mix setting. Players set their own volume with Foundry's Music, Environment and Interface sliders; a listener's Track Volume adjustment is temporary. Owners save track changes for everyone.

## [14.16.0] - 2026-11-08

### Changed

- The Sound of Silence now requires Foundry V14. 14.15.7 was the last release for Foundry V13.
- Fade-ins and end-of-track fades are capped at half the length of the track, the same cap Foundry applies to its own fades and the one crossfades already had, so the two can no longer overlap on a short track.
- Silence gaps, soundscape timers, loop timers and the loop and soundscape previews now follow the playlist's audio channel, so Environment and Interface playlists keep their own timing and volume.
- Personal Audio Mix sliders now scale the GM's mix instead of replacing it. 100% plays a track exactly as the GM mixed it, and the GM's volume changes, fades and normalization reach players who use their own mix. Saved personal volumes are reset once on each client.

### Fixed

- Pressing Previous during a crossfade no longer dips the returning track to silence before fading it back in. It continues from its current volume.
- The last track of a playlist with Loop Entire Playlist off could be faded out twice and then jump back to the first track as it ended. The fade now runs once and the playlist stops.
- Two quick changes on different personal-mix sliders both save; before, only the last one did.
- Currently Playing no longer jumps back to an older scroll position after the list was scrolled to the top.
- With Playlist Enchantment active, the Currently Playing timer no longer raises a libWrapper error every second while a track plays.

### Removed

- The `api.requestClientDiagnostics()` call and its comparison window. Client snapshots for troubleshooting now travel over Foundry's own authenticated user queries, which the Enable MCP Diagnostics tooling uses; the module's socket carries only soundscape events.

## [14.15.7] - 2026-11-07

This is the last release that supports Foundry V13. From the next release on, The Sound of Silence will require Foundry V14.

### Fixed

- Skipping to another track while a crossfade is still running no longer breaks playback. The track that was fading in keeps playing and becomes the one that fades out, the old track finishes with a short tail, and the playlist shows the right track. This covers Next, Previous, double-clicking Next and picking a track directly, for the GM and for players.
- Stopping a playlist during a crossfade fades both tracks out from where they are instead of jumping the old track back to full volume and cutting the new one.
- Changing a track's volume while it fades no longer disturbs the fade or rewrites the saved volume. The new volume applies when the fade finishes.
- Picking another track while an internal loop was mid-crossfade used to leave the loop playing underneath the new track until Stop All. The loop now stops with its track.
- A loop segment that ends exactly at the end of its track no longer advances to the next track on its first pass.
- Pausing during a loop crossfade no longer loses one pass of a limited loop count.
- Internal loops on playlists set to the Environment or Interface channel now play in that channel instead of Music.
- A track that stops while its audio was still fading can no longer start a silence gap or advance the playlist on its own.
- Segment skips sent to players during a loop crossfade are applied once the crossfade finishes instead of being dropped.
- The Fire Now button in Currently Playing works again after its first use.
- A paused track with skip-intro loops shows its paused position instead of the loop start.
- Turning Silence or Crossfade on or off from the sidebar updates the buttons on every connected client.

### Changed

- Crossfades are capped at half the length of the outgoing track, the same way Foundry caps its own fades, so a long crossfade no longer skips straight through a short track.

## [14.15.6] - 2026-11-02

### Added

- A Questions and chat link to the Discord on the GitHub new-issue page.

### Changed

- Updated documentation links to Bakshi's Bazaar Archives and the permanent Discord invite.
- Shorter, clearer hint on the diagnostics setting.

### Removed

- Removed the developer diagnostics section from the README and listing.
- Removed Ko-fi support links from the Markdown README and generated HTML listing.

## [14.15.5] - 2026-10-14

### Added

- This changelog, linked from the Foundry package page and the README.

### Changed

- Supports Foundry V13 and V14. I haven't retested V13 with this update yet.
- Updated the package description and author information.
- Reorganized the playback guide for loops, crossfades, silence gaps, Soundscapes, and playback controls.
- Clarified the libWrapper requirement for playlist playback, loops, and crossfading.

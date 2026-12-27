# Show of Hands: Targeting & Cursors changelog

**Unreleased** lists changes that haven't shipped yet.

## Unreleased

## [14.3.0] - 2026-12-27

### Changed

- Cursor Settings and Advanced Settings follow Foundry's light or dark application theme. The preview sits beside the cursor controls when space allows, and Save stays in reach on smaller windows.
- Open Profile tools to import, export, copy or reset a profile. Load defaults changes the draft. Reset saved profile takes effect when you confirm.
- Choose how idle cursors behave in one menu. Your previous preferences carry over. Individual visibility and diagnostics expand when you need them.

### Added

- Click or drag the red dot inside the enlarged cursor preview or up to 12 pixels beyond the image. Use the arrow keys for fine adjustments. The light and dark panels show where your click lands.
- Copy artwork and sizing from another cursor state or reset a single state. Save when you're happy with the draft.
- Export a cursor profile as JSON and load it into another world for review. Move the artwork separately and keep the same Foundry image paths.
- Press Shift + L to find your cursor, Shift + Y to restore your previous targets or Shift + H to temporarily hide your cursor. Change the shortcuts in Controls Configuration.
- Choose the marquee color, border width and fill opacity. You can also skip defeated tokens when dragging a box.
- Make shared GM cursors 50% larger on your own screen.

### Fixed

- Cursor controls have clearer labels for keyboard and screen reader users. Tabbing through expandable sections or moving the name label with the arrow keys no longer moves the map.
- Players without file access can see why Browse is unavailable and still enter an image path. Closing the picker returns focus to Browse when needed.

## [14.2.6] - 2026-11-29

### Added

- A small count above the targeting box shows your selection as you drag. It defaults to the top-right corner. Each player can choose Top Left in Advanced Settings. Shift-drag shows the total and how many targets are new.
- Press Escape during a targeting drag to restore your starting targets.

### Fixed

- Click to Target mode now lets a held middle-button tool such as Gnoll's Token Facing take over after the pointer moves.
- Closing Cursor Settings with unsaved edits now offers Keep Editing or Discard & Close.

### Changed

- Verified compatibility with Foundry VTT 14.371.

## [14.2.5] - 2026-11-02

### Changed

- Shorter, clearer hint on the diagnostics setting.

### Fixed

- The README and listing showed an out-of-date version number.

### Removed

- Removed the developer diagnostics section from the README and listing.

## [14.2.4] - 2026-10-25

### Added

- GM Pull Ping View world setting: fit the GM's visible map area to each viewer's screen (default), keep each viewer's zoom, or match the GM's numeric zoom (labeled Foundry VTT default). Uses Shift + hold-left-click and applies once to viewers already on the same scene and level. Different screen shapes can show extra map at the edges; Foundry's camera limits still apply. Reload all clients after updating.

### Fixed

- Private pull pings now use the current canvas zoom limits instead of clipping valid zoom levels below `0.1` or above `3`.
- Switching Show Identity on Idle off during a cursor fade no longer applies opacity twice.

### Changed

- Updated documentation links to Bakshi's Bazaar Archives and the permanent Discord invite.

### Removed

- Removed Ko-fi support links from the Markdown README and generated HTML listing.

## [14.2.3] - 2026-10-14

### Added

- This changelog, linked from the Foundry package page and the README.

### Changed

- Supports Foundry V14 only for now. I'll add newer Foundry versions after testing them.
- Updated the package description and author information.

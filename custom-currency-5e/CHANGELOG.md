# Custom Currency 5e changelog

**Unreleased** lists changes that haven't shipped yet.

## Unreleased

## [14.2.0] - 2026-12-16

### Changed

- Requires D&D 5e 6.0.6 or later. D&D 5e 5.3.3 is no longer supported.
- Verified compatibility with Foundry VTT 14.371 and D&D 5e 6.1.2.
- The converter's fields, the custom currency fields on sheets, and the convert button are now named for screen readers.

### Fixed

- The converter no longer applies an old result after you change the amount, a currency, or the market. Press **Convert** again to see the new result.
- Clicking **Apply** twice in a row can no longer convert the same coins twice.
- Typing something that is not a whole number into a custom currency field on a sheet now restores the previous amount instead of setting it to zero.
- Amounts too large to store exactly are refused instead of being saved as a rounded number.

## [14.1.8] - 2026-11-01

### Added

- Added Patreon and permanent Discord invite badges to the README and Foundry listing.

### Changed

- Shorter, clearer hint on the diagnostics setting.

## [14.1.7] - 2026-10-18

### Added

- This changelog, linked from the Foundry package page and the README.
- Custom currencies and hidden standard currencies now apply to Encounter sheets.

### Changed

- Supports Foundry V14 only for now. I'll add newer Foundry versions after testing them.
- Verified on Foundry VTT 14.369 with dnd5e 6.0.6.
- Updated the package description and author information.
- The module's website link now goes to its Foundry package page.

### Fixed

- Items priced in a custom currency show their price again on tooltips and chat cards with dnd5e 6.
- Converting coins no longer drops fractional amounts stored by other modules.
- Removed a Foundry V14 warning when physical currency links are cleared or repaired.

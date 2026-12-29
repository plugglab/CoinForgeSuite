# Changelog

All notable changes to ShopForge are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

Nothing yet.

## [1.0] - Unreleased

First build. Not yet released.

### Added
- GUI shop (`/shop`) built entirely on CoinForge's coins — any item can be
  priced in any configured coin, mixed freely within the same category.
- Bordered layout: blue-glass main menu, black-glass category/search pages,
  filler panes instead of a sparse background.
- 12 categories / 107 items out of the box: building blocks, ores & gems,
  food, wood, tools, potions, combat gear, redstone components, wool & dye,
  concrete & terracotta, plus a Gems-priced and a Tokens-priced category.
- Item tooltips with labeled `Buy Price:` / `Sell Price:` lines and clear
  per-action hints (left-click buy 1, shift-left buy a stack, right-click
  sell 1, shift-right sell everything matching in inventory).
- Search: a Search icon in the main menu, cross-category results by item
  ID or display name.
- Native **Dialog** menu support (Minecraft 1.21.6+, exposed by Paper API
  since 1.21.7) for search input and large-purchase confirmation, detected
  at runtime and falling back cleanly to a chat prompt / click-twice
  confirmation on plain Spigot or older Paper. Toggleable via
  `use-native-dialogs`.
- Clickable player head in every screen's footer showing live balances for
  every coin, refreshing on click; Close button on every screen.
- `/shop sellhand` to instantly sell whatever's in the player's main hand.
- Per-category permissions (`shopforge.category.<id>`), registered
  dynamically from `shops.yml`.

### Notes
- Compiled against Paper API 1.21.11 with Java 21 bytecode, specifically to
  access Dialog menus - a real compatibility difference from CoinForge,
  which stays on Spigot API/Java 8. See the root `README.md` for the full
  reasoning. Paper has required Java 21 to run the server at all since
  Minecraft 1.20.5, so this doesn't cost anything for servers that can run
  the Dialog feature in the first place.

[Unreleased]: #
[1.0]: #

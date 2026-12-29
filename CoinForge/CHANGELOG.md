## [1.0] - Unreleased

### Added
- Multi-coin economy: one Vault coin plus any number of custom coins,
  defined in `config.yml`.
- CoinForge can register itself as the server's Vault economy provider
  (`CoinForgeEconomy`), overriding EssentialsX/CMI/etc. by `ServicePriority`
  — or run the vault coin disabled entirely, or purely internal without
  touching Vault at all (`vault-currency.enabled` /
  `vault-currency.register-with-vault`).
- Public `CoinForgeAPI` (`dev.coinforge.plugin.api.CoinForgeAPI`) for other
  plugins (e.g. ShopForge) to read/modify balances.
- `/coins`, `/coins gui` (chest-GUI wallet with configurable per-coin
  icons), `/coins <currency>`, `/coins pay`, `/coins top` (opens a chest-GUI
  leaderboard for players, chat list for console), `/coins exchange`,
  `/coins admin give|take|set|reset`, `/coins reload`.
- Configurable pay/exchange tax as a currency sink, with a
  `coinforge.tax.bypass` permission.
- Scheduled interest payouts per currency.
- Pay cooldown.
- Per-transaction audit log (`transactions.log`).
- Per-coin data storage under `data/`, each file tagged with a
  `format-version` for future migrations.
- PlaceholderAPI expansion (`%coinforge_balance_<currency>%`,
  `%coinforge_formatted_<currency>%`).

### Notes
- Compiled against Spigot API 1.21.11 with Java 8 bytecode, deliberately
  avoiding anything Paper-exclusive, so it runs across the widest practical
  range of Spigot/Paper server versions.

[Unreleased]: #
[1.0]: #

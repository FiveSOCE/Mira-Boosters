# ValkyriaBoosters

Timed global and personal multipliers for the Mira plugin ecosystem.

## Downloads and compatibility

| Server target | Java | Final JAR name | Download |
| --- | --- | --- | --- |
| **Paper 1.18.2** | 17 | `MiraBoosters_1.18.2.jar` | [Download 1.18.2 JAR](https://github.com/FiveSOCE/Valkyria-Boosters/releases/download/dev-1.18.2/MiraBoosters_1.18.2.jar) |
| **Paper 1.21.11–26.3** | Java 21 baseline; Paper 26.3 requires Java 25 | `ValkyriaBoosters_1.21.11-26.3.jar` | [Download modern ValkyriaBoosters JAR](https://github.com/FiveSOCE/Valkyria-Boosters/releases/download/valkyria-modern-1.21.11-26.3/ValkyriaBoosters_1.21.11-26.3.jar) |

**Build status:** Modern compatibility jobs, baseline build and release download verification passed in CI. In-game testing remains outstanding.

**Installation:** Back up plugin data, remove older JAR copies and install only the build matching your server. Never install both builds together.

[Legacy source](https://github.com/FiveSOCE/Valkyria-Boosters/tree/compat/1.18.2) · [Modern source](https://github.com/FiveSOCE/Valkyria-Boosters) · [All releases](https://github.com/FiveSOCE/Valkyria-Boosters/releases)

## Dependencies and installation

- Paper 1.21.11
- Java 21
- PlaceholderAPI optional
- MiraCore 0.2.0 or newer
- MiraShop optional integration
- MiraCrates optional integration
- MiraSpawners optional integration

## How ValkyriaBoosters Works

Boosters can be global or assigned to a specific player. Each booster targets a named multiplier channel such as XP, mob drops, shop sell value, crate chance or spawner rate. In v0.1.1 the stacking mode is stored per booster instead of being one server-wide behavior. `MULTIPLY` boosters multiply together, `ADDITIVE` boosters contribute their bonus above 1.0, and `MAX` boosters establish a minimum effective multiplier floor. Mixed modes can safely coexist on the same channel, subject to the configured maximum effective multiplier.

ValkyriaBoosters handles XP and mob-drop multipliers natively. Other Mira plugins can query the public `MiraBoostersApi` for the effective multiplier on their own channels. Booster state persists across restarts and PlaceholderAPI can expose booster information to displays.

## Commands

| Command | Permission | What it does |
| --- | --- | --- |
| `/booster list` | `miraboosters.use` | Lists active boosters. |
| `/booster global <channel> <multiplier> <duration> [stacking]` | `miraboosters.admin` | Creates a timed global booster. |
| `/booster player <player> <channel> <multiplier> <duration> [stacking]` | `miraboosters.admin` | Creates a timed personal booster for a player. |
| `/booster give ...` | `miraboosters.admin` | Administrative booster-give flow supported by the command handler. |
| `/booster clear global [channel]` | `miraboosters.admin` | Clears global boosters, optionally limited to one channel. |
| `/booster clear player <player> [channel]` | `miraboosters.admin` | Clears a player's boosters, optionally limited to one channel. |
| `/booster clear all` | `miraboosters.admin` | Clears every active booster. |

Aliases: `/boosters`

## Permissions

| Permission | Default | What it does |
| --- | --- | --- |
| `miraboosters.use` | Everyone | Allows normal booster viewing/use. |
| `miraboosters.admin` | OP | Allows creating, giving and clearing boosters. |


## Integration

ValkyriaBoosters registers `MiraBoostersApi` through Bukkit services and MiraCore. Existing three/four-argument activation methods remain compatible and use the configured default stacking mode, while overloads allow integrations to specify `MULTIPLY`, `MAX` or `ADDITIVE` per booster. MiraSpawners consumes the `spawner_rate` channel directly.

## Migration compatibility

Legacy API, permission nodes and placeholder identifiers remain supported. Existing booster records, absolute expiry times and ownership are copied without overwriting destination files. Back up both data directories before migration; do not run both JARs.

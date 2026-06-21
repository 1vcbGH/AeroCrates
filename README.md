# AeroCrates

> Top-tier crates plugin for Paper — multiple open animations, a built-in pity system, virtual & physical keys, holograms, particles, and a fully in-game crate editor.

[![Paper](https://img.shields.io/badge/Paper-1.21.x-blue)](https://papermc.io/)
[![Java](https://img.shields.io/badge/Java-21-orange)](https://adoptium.net/)
[![Build](https://img.shields.io/badge/build-Maven-red)](https://maven.apache.org/)

---

## Features

- **4 open animations** — `GUI_SPIN`, `CSGO`, `ROULETTE`, `INSTANT`.
- **Pity system** — force a rare reward after N opens with no rare drop (per-crate, configurable).
- **Virtual + physical keys** — store keys in the database or give in-inventory key items (right-click to open).
- **Weighted rewards** — drop items and/or run console commands, weighted per reward, with rare flagging.
- **Reward preview GUI** — players see rewards and drop chances before opening.
- **Physical crate blocks** — bind a crate to a block, with floating holograms and ambient particles.
- **In-game editor** — create and edit crates from a GUI, no manual YAML required.
- **Rare drop broadcasts** — announce rare pulls server-wide.
- **Configurable storage** — SQLite (local) or MySQL (network), via HikariCP.
- **PlaceholderAPI** soft-depend support.

## Requirements

| | |
|---|---|
| Server | Paper `1.21.x` (api-version `1.21`) |
| Java | `21+` |
| Optional | PlaceholderAPI |

## Install

1. Download `AeroCrates-1.0.0.jar` from [Releases](../../releases) (or build it — see below).
2. Drop it in your server's `plugins/` folder.
3. Restart the server.
4. Edit `plugins/AeroCrates/config.yml` and the files in `plugins/AeroCrates/crates/`.
5. Run `/crate reload`.

## Build from source

```bash
git clone https://github.com/1vcbGH/AeroCrates.git
cd AeroCrates
mvn clean package
```

Output: `target/AeroCrates-1.0.0.jar`. HikariCP is shaded and relocated into the jar.

## Commands

Base command: `/crate` (aliases: `/crates`, `/aerocrate`).

### Player
| Command | Description |
|---|---|
| `/crate list` | List crates |
| `/crate open <crate>` | Open with a virtual key |
| `/crate preview <crate>` | View rewards and drop % |
| `/crate keys [crate]` | View your virtual keys |

### Admin (`aerocrates.admin`)
| Command | Description |
|---|---|
| `/crate editor [crate]` | Open the editing GUI |
| `/crate create <id>` | Create a new crate |
| `/crate delete <id>` | Delete a crate |
| `/crate key <crate> [amount]` | Give yourself a physical key |
| `/crate give <player> <crate> [amount] [virtual]` | Give a key to a player |
| `/crate giveall <crate> [amount] [virtual]` | Give a key to all online players |
| `/crate setblock <crate>` | Bind the block you look at |
| `/crate removeblock <crate>` | Unbind the crate block |
| `/crate reload` | Reload config |

> Keys are **physical** (inventory item) by default. Add `virtual` to store them in the database instead.

## Permissions

| Permission | Default | Grants |
|---|---|---|
| `aerocrates.use` | `true` | Base command + player subcommands |
| `aerocrates.admin` | `op` | All admin subcommands |

## Configuration

### `config.yml`
```yaml
storage:
  type: SQLITE          # SQLITE (local file) or MYSQL (network)
  mysql:
    host: localhost
    port: 3306
    database: aerocrates
    username: root
    password: ""
    pool-size: 10

settings:
  broadcast-rare: true  # announce rare drops server-wide
  pity:
    enabled: true
  bulk-amounts: [1, 5, 10]   # allowed bulk-open amounts in the GUI
```
Messages use [MiniMessage](https://docs.advntr.dev/minimessage/format.html) formatting.

### Crate file — `crates/<id>.yml`
```yaml
id: example
display-name: "Vote"
animation: CSGO          # GUI_SPIN | CSGO | ROULETTE | INSTANT
pity-threshold: 25       # force a rare after N opens with no rare. 0 = off

hologram:
  - "<gradient:#00c6ff:#0072ff><bold>VOTE CRATE</bold></gradient>"
  - "<gray>Right-click: <white>open"
  - "<gray>Left-click: <white>view rewards"
particle: PORTAL
particle-speed: 10
sound: BLOCK_ENDER_CHEST_OPEN

rewards:
  diamonds:
    display-name: "<aqua>64x Diamonds"
    icon: DIAMOND
    weight: 40           # higher weight = more common
    rare: false
    items:
      - "DIAMOND:64"
  rank:
    display-name: "<gold>VIP Rank"
    icon: NETHER_STAR
    weight: 5
    rare: true
    commands:
      - "lp user {player} parent add vip"
```

**Reward fields**
- `weight` — relative drop chance (higher = more common).
- `rare` — flags the reward for the pity system and rare broadcasts.
- `items` — `MATERIAL:amount` entries given to the player.
- `commands` — console commands run on win. `{player}` is replaced with the player name.

## Tech stack

- Paper API `1.21.10`
- HikariCP `5.1.0` (shaded, relocated)
- SQLite JDBC `3.46.1.3`
- PlaceholderAPI `2.11.6` (provided)
- Adventure MiniMessage

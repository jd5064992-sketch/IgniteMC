# Ignite

**Ignite** is a modular Minecraft plugin suite for **Paper, Purpur, Spigot, and Bukkit (1.21.x)**.

One core plugin handles the essentials of a survival/economy server. Optional **Ignite Extras** add NPCs, crates, custom mobs, and custom items — each as its own jar so you only run what you need.

---

## Suite overview

| Plugin | Jar | Role |
|--------|-----|------|
| **Ignite** | `Ignite.jar` | Core all-in-one (economy, homes, warps, shops, regions, kits, GUIs…) |
| **IgniteNPCs** | `IgniteNPCs.jar` | Custom NPCs with dialogue, commands, combat, paths |
| **IgniteCrates** | `IgniteCrates.jar` | Crates, keys, streaks, playtime rewards, key quests |
| **IgniteMobs** | `IgniteMobs.jar` | YAML custom mobs (AI, tame, ride, natural spawn, key drops) |
| **IgniteItems** | `IgniteItems.jar` | YAML custom weapons, tools, food, blocks, usable items |

All plugins target **Java 21**, **api-version 1.21**, and avoid NMS where possible so **one jar works across the 1.21.x line** on Paper / Purpur / Spigot / Bukkit.

---

## Ignite (core)

All-in-one replacement for many common plugins:

- **Economy** — balances, pay, YAML storage (SQL-ready abstraction)
- **Homes** — set / delete / teleport, limits
- **Warps** — server warps
- **TPA** — request / accept / deny
- **RTP** — random teleport
- **Server shops** — GUI categories, buy/sell, `/sell`
- **Player shops** — online shops + chest shops
- **Kits** — claim GUI, cooldowns, starter kits, player kits for shops
- **Regions** — wand selection, flags (PvP, build, mobs, etc.), enter/leave messages
- **GUI menus** — YAML-driven `/menu` (shops, homes, warps, kits, player shops)
- **Logging** — economy, shops, staff actions under `plugins/Ignite/logs/`
- **Public API** — `IgniteAPI` for economy, homes, warps

### Main commands (core)


---

## IgniteNPCs

Citizens-style NPCs without a heavy dependency stack.

- Create NPCs from living entity types (villager, zombie, golem, armor stand, …)
- **Editor GUI** — `/npc` or shift-right-click an NPC
- Click actions: player or console commands
- Dialogue lines (cycle on click)
- Look at players, wander, path points
- Hostile / attackable toggles
- Equipment + CustomModelData hooks for resource packs

---

## IgniteCrates

Crate and key system with progression hooks.

- Physical crates (right-click to open, left-click to preview)
- **Rarities:** Common → Uncommon → Rare → Epic → Legendary (weighted rolls)
- **Keys** — physical items (PDC + CustomModelData) or virtual balances
- **Cooldowns** per crate: none / hourly / daily / weekly
- **Login streaks** — `/daily` with configurable day rewards
- **Playtime rewards** — automatic keys after playtime milestones
- **Quests** — break blocks, kill mobs, walk, streak, playtime → keys


---

## IgniteMobs

MythicMobs-inspired custom mobs defined in YAML.

- One file per mob under `plugins/IgniteMobs/mobs/`
- Stats: health, damage, speed, follow range
- AI: wander, attack players, attack selected mob types
- **Tame** (item), **sit**, **fight for owner**, **rideable**
- Movement modes: land / flying / water
- Natural spawning (worlds, Y, biomes, weights)
- Soft hooks: **Ignite** regions, **IgniteCrates** key drops on kill
- Spawn eggs and `/imob spawn`

Example mobs: Fire Wolf, Sky Guardian, Reef Serpent, Pack Boar.

---

## IgniteItems

Custom items defined like mobs — one YAML per item.

| Type | Examples of options |
|------|---------------------|
| **WEAPON** | Damage, attack speed, durability, fire chance, on-hit effects |
| **TOOL** | Dig speed, preferred blocks, vein-mine, durability |
| **FOOD** | Hunger, saturation, always-edible, potion effects |
| **BLOCK** | Place a different block than the item’s base material |
| **MISC** | Right-click commands, cooldown, consume, particles |


---

## Building from source

Each module is a standard Maven project (`Java 21`, Spigot API):

```bash
cd Ignite && mvn clean package          # → target/Ignite.jar
cd IgniteNPCs && mvn clean package      # → target/IgniteNPCs.jar
cd IgniteCrates && mvn clean package    # → target/IgniteCrates.jar
cd IgniteMobs && mvn clean package      # → target/IgniteMobs.jar
cd IgniteItems && mvn clean package     # → target/IgniteItems.jar

## IgniteAbilities

Skill/ability engine for **IgniteMobs** and **IgniteItems**.

Define abilities in `plugins/IgniteAbilities/abilities/*.yml`, then bind them in `config.yml` to mob ids and item ids.

### Ability types

| Type | Use case |
|------|----------|
| `PROJECTILE` | Fireballs, arrows, custom shots |
| `METEOR` | Raining meteors on an area |
| `CHARGE` | Rush / ram attack |
| `LEAP` | Jump strike |
| `NOVA` | Point-blank AoE + potion + knockback |
| `SLASH` | Cone/arc melee burst |
| `BLINK` | Short-range teleport |
| `BUFF` | Self (or configured) potion effects |
| `PHASE` | Boss phase at HP threshold; can chain other abilities |

### Integration

- **IgniteMobs** — `mob-bindings` in config; mobs auto-cast in combat (`mob-chance`), phases on low health
- **IgniteItems** — right-click (`item-bindings`) and on-hit (`item-attack-bindings`)
- Works without those plugins via `/iability cast <id>`

### Commands

## IgniteTeams

Player teams with a shared bank, private chat, team base, alliances, and friendly-fire protection.

Soft-depends on **Ignite** for the economy (team bank). Without Ignite, a simple local balance is used so the plugin still runs.

### Features

- **Teams GUI** (`/team`) — create a team or browse and join existing ones
- **Create team** — pick a name (2–16 characters) via GUI or `/team create <name>`
- **Join / leave anytime** — `/team join <team>`, `/team leave`, or GUI buttons
- **Team bank** — shared funds; deposit/withdraw via GUI or commands (hooks Ignite economy when available)
- **Team chat** — `/tc <message>` or toggle team-chat mode so normal chat goes to the team only
- **Team base** — leader sets home with `/team sethome`; members teleport with `/team home`
- **No teammate PvP** — friendly fire off by default (configurable); allied players are protected too
- **Alliances** — leaders request, accept, or remove alliances between teams
- **Invites** — leaders can `/team invite <player>`
- Leadership passes automatically if the leader leaves; empty teams are removed

### Commands


### GUI flow

1. **Not in a team** — Create Team or Browse Teams  
2. **Create** — type the team name in chat (or `cancel`)  
3. **In a team** — My Team, Team Base, Team Bank, Team Chat, Alliances, Leave  

Bank GUI shortcuts: left-click deposit 100, right-click withdraw 100; shift for 1000.

### Config highlights

```yaml
settings:
  max-members: 12
  friendly-fire: false   # teammates (and allies) cannot hurt each other
  chat-format: "&9[Team] &f{player}&7: &f{message}"

bank:
  min-deposit: 1
  min-withdraw: 1

## IgniteHolograms

Text and item holograms plus configurable leaderboards. Final Ignite Extra.

### Features

- Create named multi-line text holograms (color codes supported)
- Floating item displays (material or item in hand, CustomModelData)
- Move, edit lines, clear lines, delete
- **Leaderboards** defined as YAML files under `plugins/IgniteHolograms/leaderboards/`
- Built-in stats: player kills, entity kills, deaths, blocks broken, playtime
- **Money** leaderboard soft-hooks **Ignite** economy when present
- Leaderboard holograms auto-refresh on an interval

### Included leaderboards

| Id | Stat |
|----|------|
| `kills` | Player kills |
| `entity_kills` | Mob kills |
| `deaths` | Deaths |
| `money` | Balance (Ignite) |
| `playtime` | Minutes online |
| `blocks_broken` | Blocks mined |

Add your own by copying a YAML in `leaderboards/` and setting `stat`, `title`, `order`, `top`, and line formats.

### Commands



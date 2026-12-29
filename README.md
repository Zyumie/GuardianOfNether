<div align="center">

[![Paper](https://raw.githubusercontent.com/intergrav/devins-badges/v3/assets/cozy/supported/paper_vector.svg)](https://papermc.io/)
[![Purpur](https://raw.githubusercontent.com/intergrav/devins-badges/v3/assets/cozy/supported/purpur_vector.svg)](https://purpurmc.org/)

---

![🔥 GuardianOfNether](https://cdn.modrinth.com/data/cached_images/f91e28a6f72d553a9b665b4d48c5f57a45174052.png)

### Advanced Nether Boss, Custom Combat & World Progression

**One boss. Three phases. Seven special attacks. The Nether is yours to reclaim.**

[![Minecraft](https://img.shields.io/badge/Minecraft-1.21%2B-47A248?style=flat-square&logo=minecraft&logoColor=white)](https://www.minecraft.net/)
[![Platform](https://img.shields.io/badge/Platform-Paper%20%7C%20Purpur-8A63D2?style=flat-square)](https://papermc.io/)
[![Version](https://img.shields.io/badge/Version-3.5-E34B4B?style=flat-square)](#)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-5865F2?style=flat-square)](#license)

---

## 🎬 Showcase

**Watch the Guardian of the Nether in action!**

[![📽️ GuardianOfNether Showcase](https://img.youtube.com/vi/gTRjXN9xVZY/maxresdefault.jpg)](https://www.youtube.com/watch?v=gTRjXN9xVZY)

*Click the preview to watch the full showcase.*

</div>

---

## 🔥 About GuardianOfNether

**GuardianOfNether** is a Minecraft plugin that transforms Nether progression into a challenging boss encounter.

Face the **Guardian of the Nether**, a powerful boss featuring three combat phases, seven special attacks and an improved AI designed to make every encounter more dynamic and unpredictable.

But there is a catch: **the Nether remains locked while the Guardian is alive.**

Defeat the boss to unlock the Nether and claim its reward: the **Chestplate of Guardian**.

** **
### ✨ Key Features

- **3 Boss Phases** — A progressive combat encounter with increasing difficulty.
- **7 Special Attacks** — Magma Floor, Sword Rain, Fire Nova, Leap Slam, Meteor Shower, Vortex and Soul Lightning.
- **Improved Boss AI** — Dynamic combat behavior and player-targeting mechanics.
- **Nether Lock System** — Prevents access to the Nether until the Guardian is defeated.
- **Exclusive Boss Reward** — Obtain the Chestplate of Guardian after defeating the boss.
- **Advanced Chestplate Protection** — Configurable inventory, container, enchantment and upgrade restrictions.
- **Customizable Death Effects** — Optional inventory clearing, enderchest clearing and villager removal.
- **Fully Configurable** — Separate configuration files for boss mechanics, Nether progression and gameplay rules.

---

## 🔧 Installation

1. Install a PaperMC or Purpur server running Minecraft 1.21 or newer.
2. Download `GuardianOfNether.jar`.
3. Place the JAR file inside your server's `plugins/` folder.
4. Restart your server.

The plugin automatically generates its configuration files inside:

`plugins/GuardianOfNether/`

- `Config.yml` — General settings and chestplate rules.
- `Boss.yml` — Boss phases, AI, attacks and minions.
- `Nether.yml` — Nether access restrictions and bypass settings.

> ⚠️ **Updating from a version older than 3.5:** Delete the old `config.yml` from the plugin folder before restarting. Configuration settings are now separated into three files.

---

## 🎮 Commands & Permissions

| Command | Description | Permission |
|---------|-------------|-------------|
| `/guardian-of-nether spawn [x y z]` | Spawns the Guardian of the Nether | `guardianofnether.spawn` |
| `/guardian-of-nether reload` | Reloads all three configuration files | `guardianofnether.reload` |
| `/guardian-of-nether nether reset` | Locks the Nether again for a new cycle | `guardianofnether.nether` |
| `/guardian-items [player]` | Gives the Chestplate of Guardian | `guardianofnether.items` |

**Command aliases:**
- `/gon`
- `/guardian`

**Additional permission:**

`guardianofnether.bypass` — Allows players to bypass the Nether lock. Configurable in `Nether.yml`.

---

## ⚙️ Configuration

GuardianOfNether uses three independent configuration files to keep settings organized and easy to manage.

| File | Description |
|------|-------------|
| `Config.yml` | Chestplate, container protection, enchantments, trims, netherite upgrades, death effects and messages. |
| `Boss.yml` | Boss settings, combat phases, AI, special attacks, minions and boss messages. |
| `Nether.yml` | Nether lock system, bypass permissions and related messages. |

### 🛡️ Chestplate Protection (`Config.yml`)

Configure container restrictions and control which modifications are allowed on the Chestplate of Guardian.

    Container-Protection:
      enabled: true
      block-all: false          # true = block ALL external inventories at once
      blocked-types:            # otherwise, only these types
        - CHEST
        - ENDER_CHEST
        - SHULKER_BOX
        # ...
      block-bundles: true
      block-item-frames: true

    Chestplate-Rules:
      enchantable: false        # enchanting table + anvil
      allow-grindstone: false
      allow-trim: false
      allow-netherite-upgrade: false

### ⚔️ Special Attacks (`Boss.yml`)

Each special attack has its own configuration, including `enabled`, `phases`, `cooldown` and individual attack settings.

| Attack | Default Phases | Description |
|--------|----------------|-------------|
| `magma-floor` | 2, 3 | Temporarily transforms the arena floor into magma. |
| `sword-rain` | 3 | Summons a deadly rain of Netherite swords. |
| `fire-nova` | 3 | Releases an expanding wave of fire around the boss. |
| `leap-slam` | 2, 3 | Leaps towards a distant player and performs a powerful slam. |
| `meteor-shower` | 3 | Calls down meteors, announced by rings of flames. |
| `vortex` | 2, 3 | Pulls nearby players towards the boss before exploding. |
| `soul-lightning` | 2, 3 | Marks areas beneath players before striking them with lightning. |

### 🌋 On Boss Death (`Config.yml`)

Customize what happens when the Guardian is defeated.

    On-Death:
      clear-inventory: false    # Clear players' inventories (the killer keeps their Guardian chestplate)
      clear-enderchest: false   # Clear players' enderchests
      kill-villagers: false     # Remove all villagers
      give-chestplate: true     # Give the Chestplate of Guardian to the killer

---

## 🧩 Compatibility

GuardianOfNether is developed for **Paper and Purpur** servers.

Compatibility may vary depending on the Minecraft version and individual API changes. Always check the release notes for each plugin version before updating a production server.

---

## 🐛 Bug Reports & Suggestions

Found a bug or have an idea for a new feature?

Please report it through the project's GitHub issue tracker.

When submitting a bug report, include:

- Minecraft version.
- Server software and version (Paper or Purpur).
- GuardianOfNether version.
- Relevant console logs or error messages.
- Steps to reproduce the issue.

Clear and detailed reports help identify problems and improve the plugin.

---

## 📄 License

**All Rights Reserved © 2026 Zyumie**

All rights reserved. Unauthorized copying, modification, redistribution or use of this software is prohibited without prior permission from the author.

---

<div align="center">

**Developed with ❤️ by Zyumie**

🔥 **GuardianOfNether** — Face the Guardian. Conquer the Nether.

</div>

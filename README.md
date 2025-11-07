# ⛏ MineWorlds

**Parallel Mining Worlds with Special Ores & Time Limits**

[![Minecraft](https://img.shields.io/badge/Minecraft-1.17--1.21+-green.svg)](https://www.spigotmc.org/)
[![Java](https://img.shields.io/badge/Java-8+-blue.svg)](https://www.java.com/)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-red.svg)](LICENSE)

> Create infinite parallel mining dimensions for your players! Eliminate grief, reduce competition, and provide a fresh mining experience every time.

---

## 🌟 Features

### 🌍 **Dual Dimension Mining**
- **Overworld mining worlds** - Classic mining with all standard ores
- **Nether mining worlds** - Ancient debris, nether gold, quartz and more
- Custom world generation with proper biomes and vegetation
- Configurable world size with safe spawn locations

### 💎 **Special Ore Blocks**
- **Diamond Blocks** (0.5%) - Rare and valuable
- **Netherite Blocks** (0.3%) - Legendary finds
- **Emerald Blocks** (0.4%) - Special rewards
- **Gold Blocks** (0.8%) - Uncommon treasures
- **Iron Blocks** (1.0%) - Common bonuses
- Particle effects and sounds when breaking special ores

### ⏰ **Time Management**
- Configurable time limits (default: 15 minutes)
- Action bar timer display with warnings
- Automatic teleport when time expires
- VIP infinite time support
- Smart cooldown system (5min overworld, 25min nether)

### 👑 **VIP Features**
- Infinite mining time
- Reduced cooldowns (5 minutes for nether)
- World revisit capability (up to 5 worlds)
- Mining history tracking

### 🛡️ **Protection & Safety**
- World border with particles and pushback
- Command blocking during teleportation
- Combat tagging protection
- Portal blocking to prevent escaping
- Death cleanup system

### 🌐 **Multi-Language Support**
Six languages included: English, Portuguese (BR), Spanish, Italian, Russian, Chinese (Simplified)

---

## 📋 Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/mine [overworld\|nether]` | Enter a mining world | `mineworlds.use` |
| `/leavemine` | Exit mining world | `mineworlds.use` |
| `/history mine` | View mining history | `mineworlds.history` |

**Aliases:**
- `/mine` → `/mineworld`, `/mw`
- `/leavemine` → `/leavemining`, `/exitmine`, `/minexit`
- `/history` → `/hist`, `/minehistory`

---

## 🔐 Permissions

| Permission | Default | Description |
|-----------|---------|-------------|
| `mineworlds.use` | `true` | Access /mine command |
| `mineworlds.vip` | `op` | VIP features (infinite time, revisit) |
| `mineworlds.admin` | `op` | Administrator access |
| `mineworlds.history` | `true` | View mining history |
| `mineworlds.history.revisit` | `op` | Revisit previous worlds |
| `mineworlds.cooldown.bypass` | `op` | Bypass cooldowns |
| `mineworlds.reload` | `op` | Reload configuration |

---

## 📦 Installation

1. Download the latest `MineWorlds-X.X.X.jar` from [Releases](../../releases)
2. Place it in your server's `plugins` folder
3. Restart your server
4. Configure `plugins/MineWorlds/config.yml` to your liking
5. Use `/mine` to create your first mining world!

---

## ⚙️ Configuration

### Basic Settings

```yaml
# Language selection
language: "en_US"  # Options: en_US, pt_BR, es_ES, it_IT, ru_RU, zh_CN

# Debug mode
debug: false
```

### World Settings

```yaml
world:
  size: 25                # World radius (50x50 area)
  min-height: -64
  max-height: 320
  display-name: "Miner"
  
  border:
    enabled: true
    damage: 0.2
    warning-distance: 5
```

### Time & Cooldowns

```yaml
time:
  default-limit: 900      # 15 minutes
  enabled: true

cooldown:
  overworld:
    time: 300             # 5 minutes
  
nether:
  enabled: true
  time-limit: 900         # 15 minutes
  cooldown:
    normal: 1500          # 25 minutes
    vip: 300              # 5 minutes
```

### Special Ores

```yaml
special-ores:
  enabled: true
  ores:
    diamond_block:
      chance: 0.005       # 0.5% spawn rate
      min-height: -64
      max-height: 16
    netherite_block:
      chance: 0.003       # 0.3% spawn rate (legendary!)
      min-height: -64
      max-height: 0
```

[View full configuration examples](docs/)

---

## 🎯 Use Cases

### For Players
- ✅ No more searching for untouched caves
- ✅ Fresh mining experience every session
- ✅ Compete for special ore blocks
- ✅ Safe mining without grief
- ✅ Personal mining dimension

### For Server Owners
- ✅ Keep your main world beautiful
- ✅ Control mining inflation with cooldowns
- ✅ Reward VIP players with special perks
- ✅ Easy configuration and setup
- ✅ Performance optimized with async generation

---

## 🔧 Requirements

- **Minecraft:** 1.17 - 1.21+
- **Server:** Spigot, Paper, or any Spigot-based fork
- **Java:** 8 or higher
- **Optional:** Vault (for economy integration)
- **Optional:** Essentials (for compatibility)

---

## 📊 Performance

MineWorlds is designed with performance in mind:

- **Async world generation** - No server freeze during world creation
- **Automatic cleanup** - Worlds are deleted after players leave
- **Smart caching** - Efficient world management
- **Optimized ore generation** - Uses noise-based algorithms
- **Configurable limits** - Control world size and tree density

---

## 🌐 Language Support

MineWorlds includes full translations for:

- 🇺🇸 **English (US)** - `en_US`
- 🇧🇷 **Portuguese (Brazil)** - `pt_BR`
- 🇪🇸 **Spanish (Spain)** - `es_ES`
- 🇮🇹 **Italian (Italy)** - `it_IT`
- 🇷🇺 **Russian (Russia)** - `ru_RU`
- 🇨🇳 **Chinese (Simplified)** - `zh_CN`

To change language, edit `config.yml`:
```yaml
language: "pt_BR"
```

---

## 📚 Documentation

- [Full Configuration Guide](docs/spigot-documentation.bbcode)
- [Commands & Permissions](docs/spigot-documentation.bbcode#commands)
- [Troubleshooting](docs/spigot-documentation.bbcode#troubleshooting)

---

## 🐛 Bug Reports & Suggestions

Found a bug or have a suggestion? Please [open an issue](../../issues) with:
- Detailed description of the problem
- Server version (Spigot/Paper)
- Minecraft version
- MineWorlds version
- Relevant console logs (enable debug mode)

---

## 📝 License

© 2024 MineServer. All rights reserved.

This plugin is proprietary software. Redistribution, modification, or reverse engineering is prohibited without explicit permission.

---

## ⭐ Support

If you enjoy MineWorlds, please consider:
- ⭐ Starring this repository
- 📢 Sharing with other server owners
- 💬 Leaving feedback and suggestions
- 🐛 Reporting bugs to help improve the plugin

---

## 🔄 Updates

Stay updated with the latest features and bug fixes:
- Watch this repository for updates
- Check [Releases](../../releases) for changelogs
- Join discussions for feature requests

---

<div align="center">

**MineWorlds** - Version 1.0.0

Made with ❤️ for the Minecraft community

[Report Bug](../../issues) · [Request Feature](../../issues) · [Documentation](docs/)

</div>

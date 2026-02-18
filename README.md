# RoyalEconomy Plugin

Complete Economy System for Minecraft 1.21.1

## Features

- Economy System with configurable currency name
- Dynamic Tax System (create taxes in-game with /taothue)
- Treasury System (can be enabled/disabled)
- Bank System (personal bank accounts)
- Shared Fund System (Owner/Trusted/Member roles)
- Statistics GUI (/ecstats) with real-time data
- PlaceholderAPI support
- LuckPerms integration for rank-based tax modifiers
- SQLite database
- Multi-language support

## Requirements

- Paper/Spigot 1.21.1+
- Java 21+
- LuckPerms
- PlaceholderAPI

## Building

### Option 1: Using Gradle (Recommended)

```bash
cd RoyalEconomy
./gradlew build
```

The compiled JAR will be in `build/libs/RoyalEconomy-1.0.0.jar`

### Option 2: Using Maven

```bash
cd RoyalEconomy
mvn clean package
```

The compiled JAR will be in `target/RoyalEconomy-1.0.0.jar`

### Option 3: Using IDE

1. Import project into IntelliJ IDEA or Eclipse
2. Let IDE download dependencies
3. Build artifact

## Installation

1. Build the plugin or download from releases
2. Place `RoyalEconomy-1.0.0.jar` in your server's `plugins` folder
3. Start the server
4. Edit `config.yml` and `lang/vi.yml` to customize
5. Use `/royaleconomy reload` to apply changes

## Commands

### Player Commands
| Command | Description |
|---------|-------------|
| `/bac` | Check balance |
| `/chuyenbac <player> <amount>` | Transfer money |
| `/topnguoigiau` | Top richest players |
| `/bank` | Bank system |
| `/quychung` | Shared fund system |
| `/thue` | View tax rates |
| `/khobac` | View treasury |
| `/ecstats` | Economy statistics GUI |

### Admin Commands
| Command | Description |
|---------|-------------|
| `/economy set/add/remove <player> <amount>` | Manage balances |
| `/taothue <id> <name> <percent>` | Create new tax type |
| `/apthue list/set/rank` | Manage taxes |
| `/khobac on/off` | Toggle treasury |
| `/layapi <type> [args]` | API for other plugins |
| `/royaleconomy reload` | Reload configuration |

## Permissions

| Permission | Description |
|------------|-------------|
| `royaleconomy.admin` | Admin access |
| `royaleconomy.balance` | Check balance |
| `royaleconomy.transfer` | Transfer money |
| `royaleconomy.top` | View top players |
| `royaleconomy.bank` | Use bank |
| `royaleconomy.fund` | Use shared fund |
| `royaleconomy.fund.create` | Create shared fund |
| `royaleconomy.tax.admin` | Admin tax commands |
| `royaleconomy.treasury` | View treasury |
| `royaleconomy.treasury.admin` | Admin treasury commands |
| `royaleconomy.stats` | View statistics |
| `royaleconomy.api` | Use API command |

## Placeholders

| Placeholder | Description |
|-------------|-------------|
| `%economy_balance%` | Player balance |
| `%economy_balance_raw%` | Raw balance number |
| `%economy_currency%` | Currency name |
| `%economy_treasury%` | Treasury balance |
| `%economy_total_supply%` | Total money supply |
| `%economy_bank_balance%` | Bank balance |
| `%economy_fund_balance%` | Fund balance |
| `%economy_tax_<id>%` | Tax percentage |
| `%economy_primary_group%` | Player's primary group |

## API Usage

```java
// Get balance
double balance = EconomyAPI.getBalance(player.getUniqueId());

// Deposit money
EconomyAPI.deposit(player.getUniqueId(), 1000, "reward");

// Withdraw money
EconomyAPI.withdraw(player.getUniqueId(), 500, "purchase");

// Get tax percentage
double taxPercent = EconomyAPI.getTaxPercent(player.getUniqueId(), "giaodich");

// Calculate tax
double tax = EconomyAPI.calculateTax(player.getUniqueId(), 1000, "giaodich");

// Format money
String formatted = EconomyAPI.format(12345.67); // "12.345,67"
```

## Configuration

### config.yml
Main configuration file containing:
- Currency settings (name, symbol, formatting)
- Tax defaults
- Bank settings
- Fund settings
- Command aliases
- Permissions

### lang/vi.yml and lang/en.yml
Language files for all messages. You can:
1. Edit existing translations
2. Create new language files
3. Set `settings.language` in config.yml

## Support

For issues and feature requests, please open an issue on GitHub.

## License

MIT License

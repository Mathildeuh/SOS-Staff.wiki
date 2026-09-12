# SOS-Staff

SOS-Staff is a free, open-source Minecraft (Paper) support-ticket plugin with a full
bidirectional Discord bridge: players open tickets in-game, staff manage them from Discord, and
live chat is relayed both ways for as long as the ticket stays open.

This wiki covers everything beyond the [README](https://github.com/Mathildeuh/SOS-Staff#readme)'s
quick overview. Start with **[Discord Setup](Discord-Setup)** if you're installing this for the
first time - nothing else works without a configured bot.

## Pages

- **[Discord Setup](Discord-Setup)** - creating the bot, intents, invite permissions, and the
  environment variable the token belongs in.
- **[Configuration](Configuration)** - every `config.yml` section explained, including the
  action-button system and its internal action keys.
- **[Commands and Permissions](Commands-and-Permissions)** - the full command and permission
  reference.
- **[Developer API](Developer-API)** - `SosStaffAPI`, the four Bukkit events, and how to soft-
  depend on this plugin from your own.

## Requirements

Paper (or a fork such as Purpur/DivineMC) **26.2 or newer**. Paper 26.2 itself requires **Java
25** to run, so that is this plugin's floor too - there is no build that runs on an older JDK.

## License

GPL-3.0. 100% free and open source; no license keys, activation, or premium tiers exist or are
planned.

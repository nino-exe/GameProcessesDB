# Game Process Database

A JSON database mapping Windows process names (`.exe`) to game/application names.

## Format

```json
[
  {
    "processName": "cs2.exe",
    "Name": "Counter-Strike 2"
  }
]
```

- **processName** — the executable filename as it appears in Task Manager
- **Name** — the human-readable game or application name

## Stats

- **Total entries:** 2,897

## Coverage

### Games
- **FPS / Shooters** — COD series (all mainline + remasters + modded clients: IW4x, IW5x, IW6x, CoD4x, Plutonium T4/T5/T6, AlterWare S1x/T7x), Battlefield series, VALORANT, CS2, Apex Legends, Halo, Titanfall, Quake, Rainbow Six, Insurgency, Squad, Hell Let Loose, BattleBit, Ready or Not, Hunt: Showdown, Escape from Tarkov, Delta Force, FragPunk, Marvel Rivals, The Finals, XDefiant
- **Battle Royale** — PUBG, Fortnite, Warzone, Apex Legends, Fall Guys, Totally Accurate Battlegrounds
- **RPG / Action** — Elden Ring, Dark Souls series, Sekiro, Bloodborne, Cyberpunk 2077, Witcher series, Baldur's Gate 3, Dragon Age, Mass Effect, Persona series, Nioh, Lies of P, Black Myth: Wukong, Hogwarts Legacy, Starfield, Avowed
- **Open World** — GTA V, RDR2, Far Cry series, Assassin's Creed series, Ghost of Tsushima, God of War, Spider-Man, Death Stranding
- **Sports** — FIFA 10–23, EA Sports FC 24/25/26, F1 2015–2024, NBA 2K series, Rocket League, Forza Horizon 4/5, Forza Motorsport, iRacing, Assetto Corsa
- **Survival / Crafting** — Rust, DayZ, Valheim, 7 Days to Die, Minecraft, Terraria, Subnautica, The Forest, Sons of the Forest, V Rising, Enshrouded, Palworld, Satisfactory, Core Keeper
- **Horror** — Resident Evil series (inc. remakes), Silent Hill, Outlast, Phasmophobia, Amnesia, SOMA, Poppy Playtime, Bendy and the Ink Machine
- **Strategy** — Civilization series, Age of Empires series, Total War series, Hearts of Iron IV, Crusader Kings II/III, Europa Universalis IV, Victoria 2/3, Stellaris, Company of Heroes series, Anno 1800
- **Fighting** — Mortal Kombat series, Tekken series, Street Fighter series, Dragon Ball FighterZ, Guilty Gear, BlazBlue, Injustice series
- **Indie** — Hades, Hollow Knight, Celeste, Undertale, Cuphead, Stardew Valley, Among Us, Lethal Company, Balatro, Vampire Survivors, Brotato, Dead Cells, Enter the Gungeon, Noita, Slay the Spire
- **MMO / Online** — World of Warcraft, Final Fantasy XIV, Lost Ark, Path of Exile 1/2, Guild Wars 2, ESO, New World, Warframe, Destiny 2

### Modded / Community Clients
- **FiveM** — `FiveM.exe`, `FiveM_GTAProcess.exe`, `CitizenFX.exe`
- **RedM** — `RedM.exe`, `RedM_GTAProcess.exe`
- **Plutonium** — T4 (WaW), T5 (BO1), T6 (BO2), IW4 (MW2), IW5 (MW3)
- **AlterWare / xLabs** — IW4x (MW2), IW5x (MW3), IW6x (Ghosts), S1x (AW), T7x (BO3)
- **CoD4x** — Modified COD4 client

### Emulators
- Ryujinx, yuzu, Sudachi (Switch)
- RPCS3 (PS3)
- Dolphin (GameCube / Wii)
- Cemu (Wii U)
- PPSSPP (PSP)
- Citra (3DS)
- RetroArch

### Minecraft Launchers
- Official Launcher, MultiMC, Prism Launcher, ATLauncher, Technic, FTB App, GDLauncher, CurseForge, Modrinth

### Creative / Music
- FL Studio (`FL64.exe`, `FL.exe`)

## Notes

- Some games share a process name (e.g. `hl2.exe` is used by multiple Source engine games)
- Launcher `.exe` entries may differ from the actual game process
- Modded client exe names can vary by version — entries reflect the most common names

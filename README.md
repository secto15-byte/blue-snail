# Blue Snail 🐌

A MapleStory Classic World helper bot for a small, private Discord community (Windia).
It answers players' questions with the math shown: where to train, accuracy and damage, EXP to the next level,
Free Market prices, drops, quests, routes and character cards.

- Runs on one person's PC, only while it is switched on.
- Read-only: it never logs into the game, never automates gameplay and never posts anywhere but its own Discord channels.
- Contact: w.nguyen16@gmail.com

## Data sources and credits

| Source | What Blue Snail uses | How |
|---|---|---|
| [NiaDB / NiaMeowDB](https://meowdb.com) | player-confirmed monster drops, guides, NPC shops, formulas, map routes | Credited as NiaDB with a link to the exact page in every answer that uses it. Automated access only with NiaMeowDB's permission and under their tool rules: one request every 10 seconds, one at a time, a named User-Agent with a contact, no cache-busting, stop on 403/429. |
| [ClassicRank](https://classicrank.com) | character ranks, pictures, gear and level history | Official API with an identified User-Agent, under 60 requests a minute, visible credit link on every card. |
| [OSMS Data Explorer](https://osmsdataexplorer.com) | game client data (monsters, items, skills, maps, quests) | CC BY 4.0 |
| [maplestory-classic.com](https://maplestory-classic.com) | daily Free Market report | credited in each report |
| [mcwo.app](https://mcwo.app), MapleOverlay | real EXP/hour from players | credited where shown |
| HeneFM, MapleFM, MesoWatch | live Free Market prices | linked in price answers |
| Nexon | official news and maintenance notices | linked |

MapleStory, its names, art and game data are property of Nexon. Fonts: Maplestory and NEXON Lv1 Gothic by NEXON Korea (free fonts).

## User-Agent

`BlueSnail/1.0 (w.nguyen16@gmail.com)`

# Non-Junctionable GFs Attacks Data Section
## General
| Offset        | Sections | Section Size |
| ------------- | ---------| -------------|
| 0x3EE0        | 16       | 20 bytes     |
<br/>

## Sections
| Offset        | Attack                   |
| ------------- | -------------------------|
| 0x3EE0        | Zantetsuken (Odin)       |
| 0x3EF4        | Rebirth Flame (Phoenix)  |
| 0x3F08        | ChocoFire (Boko)         |
| 0x3F1C        | ChocoFlare (Boko)        |
| 0x3F30        | ChocoBocle (Boko)        |
| 0x3F44        | Moogle Dance (MiniMog)   |
| 0x3F58        | Excaliber (Gilgamesh)    |
| 0x3F6C        | Excalipoor (Gilgamesh)   |
| 0x3F80        | Masamune (Gilgamesh)     |
| 0x3F94        | Excalibur (Gilgamesh)    |
| 0x3FA8        | Zantetsuken (Gilgamesh)  |
| 0x3FBC        | Angelo Rush (Angelo)     |
| 0x3FD0        | Angelo Recover (Angelo)  |
| 0x3FE4        | Angelo Reverse (Angelo)  |
| 0x3FF8        | Angelo Search (Angelo)   |
| 0x400C        | Friendship (Moomba)      |
<br/>

## Section Data
| Offset        | Lenght        | Description           |
| ------------- | --------------| ---------------------------------- |
| 0x0000        | 2 bytes       | Offset to GF attack name                |
| 0x0002        | 2 bytes       | Magic ID (decides what animation to play)       |
| 0x0004        | 1 byte        | Unknown  |
| 0x0005        | 1 byte        | GF power (used in damage formula)|
| 0x0006        | 1 byte        | Status attack enabler  |
| 0x0007        | 4 bytes       | Unknown  |
| 0x000B        | 1 byte        | Element<br/><br/> *0x00 - Non-Elemental<br/> 0x01 - Fire<br/> 0x02 - Ice<br/> 0x04 - Thunder<br/> 0x08 - Earth<br/> 0x10 - Poison<br/> 0x20 - Wind<br/> 0x40 - Water<br/> 0x80 - Holy*  |
| 0x000C        | 1 byte         | Status 1<br/><br/> *0x00 - None<br/> 0x01 - Sleep<br/> 0x02 - Haste<br/> 0x04 - Slow<br/> 0x08 - Stop<br/> 0x10 - Regen<br/> 0x20 - Protect<br/> 0x40 - Shell<br/> 0x80 - Reflect*  |
| 0x000D        | 1 byte         | Status 2<br/><br/> *0x00 - None<br/> 0x01 - Aura<br/> 0x02 - Curse<br/> 0x04 - Doom<br/> 0x08 - Invincible<br/> 0x10 - Petrifying<br/> 0x20 - Float<br/> 0x40 - Confusion<br/> 0x80 - Drain*  |
| 0x000E        | 1 byte         | Status 3<br/><br/> *0x00 - None<br/> 0x01 - Eject<br/> 0x02 - Double<br/> 0x04 - Triple<br/> 0x08 - Defend<br/> 0x10 - ???<br/> 0x20 - ???<br/> 0x40 - ???<br/> 0x80 - ???*  |
| 0x000F        | 1 byte         | Status 4<br/><br/> *0x00 - None<br/> 0x01 - Vit0<br/> 0x02 - ???<br/> 0x04 - ???<br/> 0x08 - ???<br/> 0x10 - ???<br/> 0x20 - ???<br/> 0x40 - ???<br/> 0x80 - ???*  |
| 0x0010        | 1 byte         | Status 5<br/><br/> *0x00 - None<br/> 0x01 - Death<br/> 0x02 - Poison<br/> 0x04 - Petrify<br/> 0x08 - Darkness<br/> 0x10 - Silence<br/> 0x20 - Berserk<br/> 0x40 - Zombie<br/> 0x80 - ???*  |
| 0x0011        | 1 byte         | Unknown  |
| 0x0012        | 1 byte         | Power Mod (used in damage formula) |
| 0x0013        | 1 byte         | Level Mod (used in damage formula) |
# Magic Data Section
## General
| Offset        | Sections | Section Size |
| ------------- | ---------| -------------|
| 0x021C        | 57       | 60 bytes     |
<br/>

## Section
| Offset        | Size           | Data          |
| ------------- | -------------- | ---------------------------------- |
| 0x0000        | 2 bytes        | Offset to spell name                |
| 0x0002        | 2 bytes        | Offset to spell description  |
| 0x0004        | 2 bytes        | Magic ID (decides what animation to play)       |
| 0x0006        | 1 byte         | Unknown  |
| 0x0007        | 1 byte         | Used to decide if status attack inflicts or remove the status? (more testing needed)|
| 0x0008        | 1 byte         | Spell power (used in damage formula)  |
| 0x0009        | 1 byte         | Unknown  |
| 0x000A        | 1 byte         | Default target  |
| 0x000B        | 1 byte         | Unknown  |
| 0x000C        | 1 byte         | Draw resist (how hard is the magic to draw)  |
| 0x000D        | 1 byte         | Hit count (works with meteor animation, not sure about others)  |
| 0x000E        | 1 byte         | Element<br/><br/> *0x00 - Non-Elemental<br/> 0x01 - Fire<br/> 0x02 - Ice<br/> 0x04 - Thunder<br/> 0x08 - Earth<br/> 0x10 - Poison<br/> 0x20 - Wind<br/> 0x40 - Water<br/> 0x80 - Holy* |
| 0x000F        | 1 byte         | Unknown  |
| 0x0010        | 1 byte         | Status 1<br/><br/> *0x00 - None<br/> 0x01 - Sleep<br/> 0x02 - Haste<br/> 0x04 - Slow<br/> 0x08 - Stop<br/> 0x10 - Regen<br/> 0x20 - Protect<br/> 0x40 - Shell<br/> 0x80 - Reflect*  |
| 0x0011        | 1 byte         | Status 2<br/><br/> *0x00 - None<br/> 0x01 - Aura<br/> 0x02 - Curse<br/> 0x04 - Doom<br/> 0x08 - Invincible<br/> 0x10 - Petrifying<br/> 0x20 - Float<br/> 0x40 - Confusion<br/> 0x80 - Drain*  |
| 0x0012        | 1 byte         | Status 3<br/><br/> *0x00 - None<br/> 0x01 - Eject<br/> 0x02 - Double<br/> 0x04 - Triple<br/> 0x08 - Defend<br/> 0x10 - ???<br/> 0x20 - ???<br/> 0x40 - ???<br/> 0x80 - ???*  |
| 0x0013        | 1 byte         | Status 4<br/><br/> *0x00 - None<br/> 0x01 - Vit0<br/> 0x02 - ???<br/> 0x04 - ???<br/> 0x08 - ???<br/> 0x10 - ???<br/> 0x20 - ???<br/> 0x40 - ???<br/> 0x80 - ???*  |
| 0x0014        | 1 byte         | Status 5<br/><br/> *0x00 - None<br/> 0x01 - Death<br/> 0x02 - Poison<br/> 0x04 - Petrify<br/> 0x08 - Darkness<br/> 0x10 - Silence<br/> 0x20 - Berserk<br/> 0x40 - Zombie<br/> 0x80 - ???*  |
| 0x0015        | 1 byte         | Unknown  |
| 0x0016        | 1 byte         | Status attack enabler<br/><br/> *0x00 - Disabled<br/> 0xC8 - Enabled (it seems to be used for negative statuses?)<br/> 0xFE - Enabled (it seems to be used for positive statuses?)* |
| 0x0017        | 1 byte         | Characters HP junction value |
| 0x0018        | 1 byte         | Characters STR junction value |
| 0x0019        | 1 byte         | Characters VIT junction value |
| 0x001A        | 1 byte         | Characters MAG junction value |
| 0x001B        | 1 byte         | Characters SPR junction value |
| 0x001C        | 1 byte         | Characters SPD junction value |
| 0x001D        | 1 byte         | Characters LUCK junction value |
| 0x001E        | 1 byte         | Characters EVA junction value |
| 0x001F        | 1 byte         | Characters HIT junction value |
| 0x0020        | 1 byte         | Characters J-Elem attack enabler<br/><br/> *0x00 - Non-Elemental<br/> 0x01 - Fire<br/> 0x02 - Ice<br/> 0x04 - Thunder<br/> 0x08 - Earth<br/> 0x10 - Poison<br/> 0x20 - Wind<br/> 0x40 - Water<br/> 0x80 - Holy* |
| 0x0021        | 1 byte         | Characters J-Elem attack value |
| 0x0022        | 1 byte         | Characters J-Elem defense enabler<br/><br/> *0x00 - Non-Elemental<br/> 0x01 - Fire<br/> 0x02 - Ice<br/> 0x04 - Thunder<br/> 0x08 - Earth<br/> 0x10 - Poison<br/> 0x20 - Wind<br/> 0x40 - Water<br/> 0x80 - Holy* |
| 0x0023        | 1 byte         | Characters J-Elem defense value |
| 0x0024        | 2 bytes        | Characters J-Status attack enabler<br/><br/> *0x0000 - None<br/> 0x0001 - Death<br/> 0x0002 - Poison<br/> 0x0004 - Petrify<br/> 0x0008 - Darkness<br/> 0x0010 - Silence<br/> 0x0020 - Berserk<br/> 0x0040 - Zombie<br/> 0x0080 - Sleep<br/> 0x0100 - Slow<br/> 0x0200 - Stop<br/> 0x0400 - Curse (unused for attack)<br/> 0x0800 - Confusion<br/> 0x1000 - Drain* |
| 0x0026        | 1 byte         | Characters J-Status attack value |
| 0x0027        | 2 bytes        | Characters J-Status defense enabler<br/><br/> *0x0000 - None<br/> 0x0001 - Death<br/> 0x0002 - Poison<br/> 0x0004 - Petrify<br/> 0x0008 - Darkness<br/> 0x0010 - Silence<br/> 0x0020 - Berserk<br/> 0x0040 - Zombie<br/> 0x0080 - Sleep<br/> 0x0100 - Slow<br/> 0x0200 - Stop<br/> 0x0400 - Curse<br/> 0x0800 - Confusion<br/> 0x1000 - Drain* |
| 0x0029        | 1 byte         | Characters J-Status defense value |
| 0x002A        | 1888888bytes       | Unknown  |
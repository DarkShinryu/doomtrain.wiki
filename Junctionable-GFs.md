# Junctionable GFs Data Section
## General
| Offset        | Sections | Section Size |
| ------------- | ---------| -------------|
| 0x0F78        | 16       | 132 bytes     |
<br/>

## Sections
| Offset        | G-Force      |
| ------------- | ------------ |
| 0x0F78        | Quetzacotl   |
| 0x0FFC        | Shiva        |
| 0x1080        | Ifrit        |
| 0x1104        | Siren        |
| 0x1188        | Brothers     |
| 0x120C        | Diablos      |
| 0x1290        | Carbuncle    |
| 0x1314        | Leviathan    |
| 0x1398        | Pandemona    |
| 0x141C        | Cerberus     |
| 0x14A0        | Alexander    |
| 0x1524        | Doomtrain    |
| 0x15A8        | Bahamut      |
| 0x162C        | Cactuar      |
| 0x16B0        | Tonberry     |
| 0x1734        | Eden         |
<br/>

## Section Structure
| Offset        | Lenght         | Description           |
| ------------- | -------------- | ---------------------------------- |
| 0x0000        | 2 bytes       | Offset to GF attack name                |
| 0x0002        | 2 bytes       | Offset to GF attack description  |
| 0x0004        | 2 bytes       | Magic ID (decides what animation to play)       |
| 0x0006        | 1 byte        | Unknown  |
| 0x0007        | 1 byte        | GF power (used in damage formula)|
| 0x0008        | 5 bytes       | Unknown  |
| 0x000D        | 1 byte        | Element<br/><br/> *0x00 - Non-Elemental<br/> 0x01 - Fire<br/> 0x02 - Ice<br/> 0x04 - Thunder<br/> 0x08 - Earth<br/> 0x10 - Poison<br/> 0x20 - Wind<br/> 0x40 - Water<br/> 0x80 - Holy*  |
| 0x000E        | 1 byte        | Status attack 1<br/><br/> *0x00 - None<br/> 0x01 - Death<br/> 0x02 - Poison<br/> 0x04 - Petrify<br/> 0x08 - Darkness<br/> 0x10 - Silence<br/> 0x20 - Berserk<br/> 0x40 - Zombie<br/> 0x80 - ???* |
| 0x000F        | 1 byte        | Unknown  |
| 0x0010        | 1 byte        | Status attack 2<br/><br/> *0x00 - None<br/> 0x01 - Sleep<br/> 0x02 - Haste<br/> 0x04 - Slow<br/> 0x08 - Stop<br/> 0x10 - Regen<br/> 0x20 - Protect<br/> 0x40 - Shell<br/> 0x80 - Reflect*  |
| 0x0011        | 1 byte        | Status attack 3<br/><br/> *0x00 - None<br/> 0x01 - Aura<br/> 0x02 - Curse<br/> 0x04 - Doom<br/> 0x08 - Invincible<br/> 0x10 - Petrifying<br/> 0x20 - Float<br/> 0x40 - Confusion<br/> 0x80 - Drain*  |
| 0x0012        | 1 byte        | Status attack 4<br/><br/>*0x00 - None<br/> 0x01 - Eject<br/> 0x02 - Double<br/> 0x04 - Triple<br/> 0x08 - Defend<br/> 0x10 - ???<br/> 0x20 - ???<br/> 0x40 - ???<br/> 0x80 - ???*  |
| 0x0013        | 1 byte        | Status attack 5<br/><br/> *0x00 - None<br/> 0x01 - Vit0<br/> 0x02 - ???<br/> 0x04 - ???<br/> 0x08 - ???<br/> 0x10 - ???<br/> 0x20 - ???<br/> 0x40 - ???<br/> 0x80 - ???*  |
| 0x0014        | 1 byte        | GF HP Modifier (used in GF HP formula)  |
| 0x0015        | 6 bytes       | Unknown  |
| 0x001B        | 1 byte        | Status attack enabler |
| 0x001C        | 2 bytes       | Unknown  |
| 0x001E        | 1 byte        | Ability  |
| 0x001F        | 3 bytes       | Unknown  |
| 0x0022        | 1 byte        | Ability  |
| 0x0023        | 3 bytes       | Unknown  |
| 0x0026        | 1 byte        | Ability  |
| 0x0027        | 3 bytes       | Unknown  |
| 0x002A        | 1 byte        | Ability  |
| 0x002B        | 3 bytes       | Unknown  |
| 0x002E        | 1 byte        | Ability  |
| 0x002F        | 3 bytes       | Unknown  |
| 0x0032        | 1 byte        | Ability  |
| 0x0033        | 3 bytes       | Unknown  |
| 0x0036        | 1 byte        | Ability  |
| 0x0037        | 3 bytes       | Unknown  |
| 0x003A        | 1 byte        | Ability  |
| 0x003B        | 3 bytes       | Unknown  |
| 0x003E        | 1 byte        | Ability  |
| 0x003F        | 3 bytes       | Unknown  |
| 0x0042        | 1 byte        | Ability  |
| 0x0043        | 3 bytes       | Unknown  |
| 0x0046        | 1 byte        | Ability  |
| 0x0047        | 3 bytes       | Unknown  |
| 0x004A        | 1 byte        | Ability  |
| 0x004B        | 3 bytes       | Unknown  |
| 0x004E        | 1 byte        | Ability  |
| 0x004F        | 3 bytes       | Unknown  |
| 0x0052        | 1 byte        | Ability  |
| 0x0053        | 3 bytes       | Unknown  |
| 0x0056        | 1 byte        | Ability  |
| 0x0057        | 3 bytes       | Unknown  |
| 0x005A        | 1 byte        | Ability  |
| 0x005B        | 3 bytes       | Unknown  |
| 0x005E        | 1 byte        | Ability  |
| 0x005F        | 3 bytes       | Unknown  |
| 0x0062        | 1 byte        | Ability  |
| 0x0063        | 3 bytes       | Unknown  |
| 0x0066        | 1 byte        | Ability  |
| 0x0067        | 3 bytes       | Unknown  |
| 0x006A        | 1 byte        | Ability  |
| 0x006B        | 3 bytes       | Unknown  |
| 0x006E        | 1 byte        | Ability  |
| 0x006F        | 1 byte        | Unknown  |
| 0x0070        | 1 byte        | Quezacolt compatibility  |
| 0x0071        | 1 byte        | Shiva compatibility  |
| 0x0072        | 1 byte        | Ifrit compatibility  |
| 0x0073        | 1 byte        | Siren compatibility  |
| 0x0074        | 1 byte        | Brothers compatibility  |
| 0x0075        | 1 byte        | Diablos compatibility  |
| 0x0076        | 1 byte        | Carbuncle compatibility  |
| 0x0077        | 1 byte        | Leviathan compatibility  |
| 0x0078        | 1 byte        | Pandemona compatibility  |
| 0x0079        | 1 byte        | Cerberus compatibility  |
| 0x007A        | 1 byte        | Alexander compatibility  |
| 0x007B        | 1 byte        | Doomtrain compatibility  |
| 0x007C        | 1 byte        | Bahamut compatibility  |
| 0x007D        | 1 byte        | Cactuar compatibility  |
| 0x007E        | 1 byte        | Tonberry compatibility  |
| 0x007F        | 1 byte        | Eden compatibility  |
| 0x0080        | 2 bytes       | Unknown  |
| 0x0082        | 1 byte        | Power Mod (used in damage formula) |
| 0x0083        | 1 byte        | Level Mod (used in damage formula) |
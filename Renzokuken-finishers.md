# Renzokuken Finishers Data Section
## General
| Offset        | Sections | Section Size |
| ------------- | ---------| -------------|
| 0x3744        | 4        | 24 bytes      |
<br/>

## Sections
| Offset        | Limit         |
| ------------- | ------------- |
| 0x3744        | Rough Divide  |
| 0x375C        | Fated Circle  |
| 0x3774        | Blasting Zone |
| 0x378C        | Lion Heart    |
<br/>

## Section Data
| Offset        | Lenght        | Description                       |
| ------------- | --------------| --------------------------------- |
| 0x0000        | 2 bytes       | Offset to limit name              |
| 0x0002        | 2 bytes       | Offset to limit description       |
| 0x0004        | 4 bytes       | Unknown                           |
| 0x0008        | 1 byte        | Strenght                          |
| 0x0009        | 3 bytes       | Unknown                           |
| 0x000C        | 1 byte        | Maybe number of hits? (First 3 have 0x01,<br/> Lionhearth has 0x11 = 17 = Lionheart number of hits)                           |
| 0x000D        | 11 bytes       | Unknown                           |
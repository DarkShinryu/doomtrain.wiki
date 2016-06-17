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

## Section Structure
| Offset        | Lenght        | Description                 |
| ------------- | --------------| --------------------------- |
| 0x0000        | 2 bytes       | Offset to limit name        |
| 0x0002        | 2 bytes       | Offset to limit description |
| 0x0004        | 2 bytes       | Magic ID                    |
| 0x0006        | 1 byte        | Attack Type                 |
| 0x0007        | 1 byte        | Unknown                     |
| 0x0008        | 1 byte        | Attack power                |
| 0x0009        | 1 byte        | Unknown                     |
| 0x000A        | 1 byte        | Target info                 |
| 0x000B        | 1 byte        | Unknown                     |
| 0x000C        | 1 byte        | Hit count                   |
| 0x000D        | 11 bytes      | Unknown                     |
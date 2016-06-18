# Temporary Characters Limit Breaks
## General
| Offset        | Sections | Section Size |
| ------------- | ---------| -------------|
| 0x4480        | 5        | 24 bytes     |
<br/>

## Sections
| Offset        | Ability        |
| ------------- | -------------- |
| 0x4480        | No Mercy       |
| 0x4498        | Ice Strike     |
| 0x44B0        | Desperado      |
| 0x44C8        | Blood Pain     |
| 0x44E0        | Massive Anchor |
<br/>

## Section Structure
| Offset        | Lenght        | Description                         |
| ------------- | --------------| ----------------------------------- |
| 0x0000        | 2 bytes       | Offset to limit name                |
| 0x0002        | 2 bytes       | Offset to limit description         |
| 0x0004        | 2 bytes       | Magic ID                            |
| 0x0006        | 1 byte        | Attack Type                         |
| 0x0007        | 1 byte        | Attack Power                        |
| 0x0008        | 2 bytes       | Unknown                             |
| 0x000A        | 1 byte        | Target Info                         |
| 0x000B        | 1 bytes       | Unknown                             |
| 0x000C        | 1 byte        | Hit Count                           |
| 0x000D        | 11 bytes      | Unknown                             |
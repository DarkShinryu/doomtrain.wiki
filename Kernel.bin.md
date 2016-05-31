| Offset        | Size          | Data          |
| ------------- | ------------- | ---------------------------------- |
| 0x0000        | 4 bytes       | Number of sections                 |
| 0x0004        | 4 bytes       | Offset to **battle commands** section  |
| 0x0004        | 4 bytes       | Offset to **battle commands** section  |
| 0x0004        | 4 bytes       | Offset to **battle commands** section  |
| 0x0004        | 4 bytes       | Offset to **battle commands** section  |
| 0x0004        | 4 bytes       | Offset to **battle commands** section  |
| 0x0004        | 4 bytes       | Offset to **battle commands** section  || 0x0004        | 4 bytes       | Offset to **battle commands** section  |


--------HEADER SECTION--------
1  - 0x0000 - Number of sections
2  - 0x0004 - offset to each section

--------DATA SECTION--------
1  - 0x00E4 - Battle commands - 39 items - 8 bytes each
2  - 0x021C - Magic data - 57 items - 60 bytes each
3  - 0x0F78 - Junctionable GFs - 16 items - 132 bytes each
4  - 0x17B8 - Enemy attacks, see: http://gamehacking.org/czardragon/FF8/FF8.TXT
5  - 0x35B8 - Weapons - 33 items - 12 bytes each
6  - 0x3744 - Renzokuken finishers - 4 items - 24 bytes each
7  - 0x37A4 - Characters - 11 items - 36 bytes each
8  - 0x3930 - Battle items - 33 items - 24 bytes each
9  - 0x3C48 - Non-battle item name and description offsets - 166 items - 4 bytes each
10 - 0x3EE0 - Non-junctionable GF attacks - 16 items - 20 bytes each
11 - 0x4020 - Command ability data - 12 items - 16 bytes each
12 - 0x40E0 - Junction abilities - 20 items - 8 bytes each
13 - 0x4180 - Command abilities - 19 items - 8 bytes each
14 - 0x4218 - Stat percentage increasing abilities - 19 items - 8 bytes each
15 - 0x42B0 - Character abilities - 20 items - 8 bytes each
16 - 0x4350 - Party abilities - 5 items - 8 bytes each
17 - 0x4378 - GF abilities - 9 items - 8 bytes each
18 - 0x43C0 - Menu abilities - 24 items - 8 bytes each
19 - 0x4480 - Temporary character limit breaks - 5 items - 24 bytes each
20 - 0x44F8 - Blue magic (Quistis limit break) - 16 items - 16 bytes each
21 - 0x45F8 - ? - 64 items - 8 bytes each
22 - 0x47F8 - Shot (Irvine limit break) - 8 items - 24 bytes each
23 - 0x48B8 - Duel (Zell limit break) - 10 items - 32 bytes each
24 - 0x49F8 - ?
25 - 0x4A5C - Rinoa limit breaks - 2 items - 8 bytes each
26 - 0x4A6C - Rinoa limit breaks - 5 items - 20 bytes each
27 - 0x4AD0 - ?
28 - 0x4B0C - ? - 16 bytes each?
29 - 0x4C0C - Devour - 16 items - 12 bytes each
30 - 0x4CCC - ?
31 - 0x4D08 - Misc text pointers - 128 items - 2 bytes each

--------TEXT SECTION--------
32 - 0x4E08 - Battle command text
33 - 0x5188 - Magic text
34 - 0x57B0 - Junctionable GF text
35 - 0x59F0 - Enemy attack text
36 - 0x619C - Weapon text
37 - 0x62F8 - Renzokuken finishers text
38 - 0x6364 - Character names
39 - 0x63A0 - Battle item names
40 - 0x6768 - Non-battle item names
41 - 0x7C28 - Non-junctionable GF attack name
42 - 0x7CDC - Junction abilities text
43 - 0x7E9C - Command abilities text
44 - 0x8000 - Stat percentage increasing abilities text
45 - 0x81A8 - Character ability text
46 - 0x84A8 - Party ability text
47 - 0x8540 - GF ability text
48 - 0x862C - Menu ability text
49 - 0x89C0 - Temporary character limit break text
50 - 0x8A40 - Blue magic text
51 - 0x8C24 - Shot text
52 - 0x8D0C - Duel text
53 - 0x8E04 - Rinoa limit break text
54 - 0x8E38 - Rinoa limit break text
55 - 0x8E74 - Devour text
56 - 0x8F74 - Misc text
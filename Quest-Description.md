Contains quest name, win/fail condition text and quest description.

MH2 adds category, Subquest A/B and requestor.

# Header
Contains pointers to JIS strings.

| Offset | MH | MH2 |
| - | - | - |
| 0x00 | Quest name | Category |
| 0x04 | Goal Text | Quest name |
| 0x08 | Fail condition | Subquest A |
| 0x0B | Quest description | Subquest B |
| 0x10 |  | Success condition |
| 0x14 |  | Fail conditions |
| 0x18 |  | Requestor |
| 0x1B |  | Description |

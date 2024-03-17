The HROS chunk starts with an 8-byte IFF header, followed by a LE uint32 set to 4, followed by a list of each hero loaded at the time the map was created, sorted alphabetically by filename. 

Each entry starts with a pascal string storing the hero's INI filename. This is followed by 26 bytes, which encode the current state of the hero (On map, xp, etc). The exact meaning of this data is not known.

When a hero has not been used in the map in some way, the state data is 18 null bytes, followed by 4 bytes of 0xFF, followed by 4 null bytes:
```
0x 0000 0000 0000 0000 0000 0000 0000 0000 0000 FFFF FFFF 0000 0000
```

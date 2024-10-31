Welcome to the tgmlib wiki!
This is very much a work in progress, so this information is incomplete and subject to change.

The first section of this project consists of decoding and parsing .TGM files, the format used for Kohan: Ahriman's Gift maps and saved games.
Like all of the proprietary file formats used by the game, .TGM is built on the [Interchange File Format (IFF)](https://en.wikipedia.org/wiki/Interchange_File_Format), so the data is stored in a series of named chunks. Each chunk consists of a four character identifier, followed by a big-endian int32 containing the offset to the end of the chunk. The following is a list of the chunks in a .TGM, and what they are for:
1. FORM - Declares the specific type of IFF file, as well as the size
2. HEDR - Contains 12 bytes of data that are both required and the same across all .TGMs
3. GVER - Contains a string detailing the version of the game the .TGM was created with (primarily for loading save games)
4. EDTR - Contains the map name and description, and other data displayed when selecting a map in multiplayer/custom scenario. Contains data for all the Kingdoms, Teams, and Players in the map.
5. [[MPST|MPST Chunk]] - Map Editor Statistics
6. [[MGRD|MGRD Chunk]] - Contains the terrain types of each map tile
7. [[RADR|RADR Chunk]] - Not Required (Chunk can be fully deleted from maps)
8. [[FTRS|FTRS Chunk]] - Contains a list of all the Features present in the map
9. [[FIDX|FIDX Chunk]] - Not Required (Chunk can be fully deleted from maps)
10. [[CMPG|CMPG Chunk]] - Not Required (Chunk can be fully deleted from maps)
11. TECH - Contains a list of technologies known by each player
12. [[GAME|GAME Chunk]] - Contains a list of all editor IDs in use
13. [[SIM |SIM· Chunk]] - (4th character is a space) Unknown
14. MMGR - Unknown
15. TYPE - Contains a list of each graphical object loaded, along with its type(s). Objects in the OBJS chunk each have an index value pointing to the matching object type in this chunk.
16. [[HROS|HROS Chunk]] - Contains a list of all loaded heroes at each experience level
17. PLRS - Contains data for each Player (including Independent)
18. OBJS - Contains a list of every Building or Company on the map, with all of its associated data
19. OIDX - Not Required (Chunk can be fully deleted from maps)
20. [[TRGS|TRGS Chunk]] - Contains Game Triggers
21. SAIP - Not Required (Chunk can be fully deleted from maps)
22. SAIM - Not Required (Chunk can be fully deleted from maps)
23. TRTY - Not Required (Chunk can be fully deleted from maps)
24. QLOG - Not Required (Chunk can be fully deleted from maps)
25. DLIS - Not Required (Chunk can be fully deleted from maps)
26. ONMS - Not Required (Chunk can be fully deleted from maps)
27. MLOG - Not Required; Contains plain-text logs from the map editor (Chunk can be fully deleted from maps)

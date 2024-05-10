The TRGS Chunk contains all the Triggers for the map. The chunk starts with an 8-byte IFF header, followed by 4 unknown bytes, usually `0x01 00 00 00`. This is followed by the next trigger id and the number of triggers, each stored as a Little Endian (LE) int32. This is followed by the individual triggers, in the format described below.

Each Trigger Sub-Chunk

TODO!
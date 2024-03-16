The SIM· chunk is unique in having only three characters in the chunk name. Because all IFF chunks are required to have a four character name, the final character is a regular ascii space, represented here by an interpunct (·)

The body of the SIM· chunk is always 12 bytes long, and consists of three parts.
1. LE uint32 set to 3
2. LE uint32 containing the elapsed game ticks
3. LE float32 set to 16, the ticks per second

In map files, this will always be ```0x0300 0000 0000 0000 0000 8041```. 
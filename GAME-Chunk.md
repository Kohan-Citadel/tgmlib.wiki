This chunk keeps track of which editor IDs have been used so far, as well as how they correspond to objects.
Following the 8-byte IFF header, there is a little-endian (LE) int32 storing the starting ID (this is always 1), followed by another LE int32 storing the next ID to use. If for whatever reason the specified ID is not actually available, the lowest unset bit (higher than the highest set bit) will be set to one and the result used as the new editor ID.

Next is a block of 0x8000 (32768) int16, each one corresponding to the editor IDs 0 through 32767. It is followed by a LE int32 holding the number of IDs (0x8000).

This is followed by 0x8000 __bits__ (4096 bytes), each one corresponding to IDs 0 through 32767. Setting a bit to 1 will cause the corresponding object to be loaded; setting it to 0 will prevent the object from being loaded.

The meaning of the remaining 68 bytes is unknown. It appears they can be safely nulled.
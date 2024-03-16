Like all chunks, the FTRS chunk starts with an 8-byte IFF header. Following the header is a little-endian (LE) int32 that must be set to 2; otherwise, the game skips the chunk and no Features will be loaded.
The rest of the chunk is composed of a list of every Feature on the map. A Feature looks like this:
```
| 10 08 | tt tt | id id id id | se se se se | sw sw sw sw | 09 fl |
| hedr  |  type |  editor id  | position SE | position SW |  flag |
```
<table>
<tr><th>Description of byte fields</th></tr>
<tr><td>

| Name | Size | Description |
| --- | --- | --- |
| hedr | 2 bytes | Marks beginning of Feature entry. Always 0x1008 |
| type | LE uint16 | Zero-indexed position of Feature type in TYPE chunk |
| editor id | LE uint32 | Unique object ID (shown when editing an object in the Map Editor) |
| position SE | LE float32 | Position of center of Feature along the South-East axis ( (0,0) is North corner) |
| position SW | LE float32 | Position of center of Feature along the South-West axis ( (0,0) is North corner) |
| flag | BE int16 | <p>This is normally 0x09F2. If the last digit is 0 instead of 2, there will be an additional 4 bytes of data.<br>Its meaning is unknown and it can be deleted without affecting the Feature</p> |
</td></tr>
</table>

The final Feature entry always has type set to 0xFFFF and serves to mark the end of the chunk.
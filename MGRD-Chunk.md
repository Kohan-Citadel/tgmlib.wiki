The MGRD chunk, short for Map Grid, is a list containing each tile of the map. A tile is stored as two bytes, with the first byte encoding the two terrain types comprising the tile, and the second byte encoding which terrain type to show on the minimap and how the tile is divided visually between the terrain types, as well as whether or not units can walk across it.

<table>
<tr><th><p>Byte 1: Terrain Types<br>(Sorted to match order in Editor)</p></th><th>Byte 2: Minimap Display</th><th>Byte 2: Visual Layout</th></tr>
<tr><td>

| 4-bit code | terrain type |
| :---: | :---: |
| 0x0 | Grass |
| 0x3 |	Beach |
| 0x2 |	Corrupt |
| 0x5 |	Desert |
| 0xE |	Evil |
| 0x6 |	Forest |
| 0xF |	Forest2 |
| 0x7 |	Hills |
| 0x4 |	Jungle |
| 0xC |	Mountain |
| 0x1 |	Rough |
| 0x8 |	Snow |
| 0x9 |	snow Forest |
| 0xA |	Snow Mountain |
| 0xB |	Water |

</td><td>

| 4-bit code | Terrain displayed | Blocking? |
| :---: | :---: | :---: |
| 0x0 | 1st Terrain |
| 0x1 |	1st Terrain | No |
| 0x2 |	1st Terrain |
| 0x3 |	1st Terrain | Yes |
| 0x4 |	2nd Terrain |
| 0x5 |	2nd Terrain |
| 0x6 |	2nd Terrain |
| 0x7 |	2nd Terrain |
| 0x8 | 1st Terrain |
| 0x9 |	1st Terrain |
| 0xA |	1st Terrain |
| 0xB |	1st Terrain |
| 0xC |	2nd Terrain |
| 0xD |	2nd Terrain |
| 0xE |	2nd Terrain |
| 0xF |	2nd Terrain |

</td><td>

| 4-bit value | Image | 
| :---: | --- |
| 0x0 | ![0x0](https://github.com/Kohan-Citadel/tgmlib/assets/44327463/891198cd-b588-4f0c-9ae3-fcbb0edb61f6) |
| 0x1 |	![0x1](https://github.com/Kohan-Citadel/tgmlib/assets/44327463/d09b6710-fc4c-4149-a207-1e4d6101c0e3) |
| 0x2 |	![0x2](https://github.com/Kohan-Citadel/tgmlib/assets/44327463/c592440f-8e75-41a3-9aef-7277182c99d7) |
| 0x3 |	![0x3](https://github.com/Kohan-Citadel/tgmlib/assets/44327463/47e558a7-4c19-46c1-a72e-a7d86ef68ba2) |
| 0x4 |	![0x4](https://github.com/Kohan-Citadel/tgmlib/assets/44327463/93cb430b-cf79-4d3b-99e4-2b49fe486f0f) |
| 0x5 |	![0x5](https://github.com/Kohan-Citadel/tgmlib/assets/44327463/396ba3f1-32ed-465b-95a1-7d3e532ad49e) |
| 0x6 |	![0x6](https://github.com/Kohan-Citadel/tgmlib/assets/44327463/8efaca0a-7c03-4e3f-89fc-451632235bdc) |
| 0x7 |	![0x7](https://github.com/Kohan-Citadel/tgmlib/assets/44327463/4b3c8c95-829b-4b96-b5d5-523c78b5e3b0) |
| 0x8 |	![0x8](https://github.com/Kohan-Citadel/tgmlib/assets/44327463/eaf0817a-39a5-4f6b-ba41-b330826b783f) |
| 0x9 |	![0x9](https://github.com/Kohan-Citadel/tgmlib/assets/44327463/2184836c-ddda-4279-af33-89219a587fd0) |
| 0xA |	![0xA](https://github.com/Kohan-Citadel/tgmlib/assets/44327463/5c162a7e-c64c-4756-84ed-21784b0c77d3) |
| 0xB |	![0xB](https://github.com/Kohan-Citadel/tgmlib/assets/44327463/c0262bda-5ed1-4bd9-9b60-d7f2880ce53d) |
| 0xC |	![0xC](https://github.com/Kohan-Citadel/tgmlib/assets/44327463/f4e2d144-e850-482b-89bf-47be91b09a89) |
| 0xD |	![0xD](https://github.com/Kohan-Citadel/tgmlib/assets/44327463/cd9e3a28-afbe-4c79-87ca-38ae303cd251) |
| 0xE |	![0xE](https://github.com/Kohan-Citadel/tgmlib/assets/44327463/ad916965-f5f0-432c-9b2e-6761a6c7bead) |
| 0xF | ![0xF](https://github.com/Kohan-Citadel/tgmlib/assets/44327463/f32cd7df-8aa8-4e3a-80d7-f2851ccfb588) |

</td></tr> </table>

**Setting the minimap display value to 0x0, 0x4, 0x8, or 0xC while the visual layout is 0x0 will cause the tile to behave oddly when overwriting it using the in-game editor and will lead to crashes in most cases**





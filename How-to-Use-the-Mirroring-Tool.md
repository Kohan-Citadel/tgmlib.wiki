## What is this? How does it work?
This tool was created to make designing and updating set maps for the Kohan Duels format faster, easier, and more accessible. It works by reading in an existing .TGM map file, mirroring part of the map (including terrain, doodads, buildings, features, etc), then saving the mirrored version to a new .TGM map file. This tool can be used for making both 2 and 4 start position maps, which can then be used with the Kohan Duels Map Generator to randomize player starting locations and customize faction, heroes, gold, etc, while still allowing for scenario triggers to work correctly.

The general workflow should be as follows:
1) Create a blank map
2) Design 1/2 or 1/4 of the map, making sure to stay within the confines of the quadrants (see imgs below)
3) Run the tool and export the mirrored version for testing.
4) Make any necessary changes to the original "partial" map (from step 2), then mirror again and check test
5) Repeat 4) until satisfied.
6) You can optionally add hand-done detailing or edits to the finished map, but remember that you'll have to do them again every time you update the original "partial" map.

## Explanation of GUI elements
![image](https://github.com/user-attachments/assets/fff801d5-f5a4-4ee2-9001-8887eb01f3b4)

Above is the current GUI layout of the map mirroring tool. From top to bottom, the elements are as follows:
* **Select Map**: this button opens a file browser and allows you to select the map you want to mirror
* **Region Size**: this dropdown has two options: "Half Map" and "Quarter Map". This refers to the size of the region that is going to be copied. Generally, this should be "Half Map" for maps with 2 starting positions (think Cave of Fear), and "Quarter Map" for maps with 4 starting locations.
* **Region Position**: this dropdown has an option for each of the cardinal directions, as well as the half-way point between each one. The selected region will copied into the rest of the map when you run the tool, so make sure this lines up with the part of the map that you've been editing! The two images below show which label corresponds to which part of the map when "Quarter Map" is selected for the **Region Size**:

![image](https://github.com/user-attachments/assets/07953341-4b89-4cd0-8c50-93a6730b9343)
![image](https://github.com/user-attachments/assets/69f47fef-cf4f-4c92-bc30-5182401467a3)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;As we can see, "East" would be the most appropriate choice for the example map, as most of the edited terrain lies in that quadrant.

* **Symmetry Type**: this dropdown has two options, "Reflect" and "Rotate". This option is ignored when **Region Size** is set to "Quarter Map", as there is no way to create a reflected symmetry in that situation. When **Region Size** is set to "Half Map", **Symmetry Type** has the following effect:
![image](https://github.com/user-attachments/assets/6034539e-277f-4020-8153-f7a8a508f719)
![image](https://github.com/user-attachments/assets/c5ddbb16-de55-4035-a765-a12914fb1488)
![image](https://github.com/user-attachments/assets/a8012bed-d42b-48c1-baab-d69f80763661)

* **Mirror Map**: this button will compute the selected mirroring and display a preview in the right hand side of the window. This may take some time on larger maps, so have patience. Changing the earlier settings and clicking this button again will update the preview.
* **Save Map**: this button will save the mirrored map as a .TGM which can be loaded into Kohan. By default, the new map will have the same name as the original, but with "-mirrored" appended to the end. Feel free to call it whatever you like.
* **Back to Menu**: clicking this button will take you back to the main menu where you can select one of the other tools

## How to use the map mirroring tool
1) download the latest version [here](https://github.com/Kohan-Citadel/tgmlib/releases/latest)
2) launch tgmtool.exe. You'll likely get a popup looking like this: 
<img src="https://github.com/user-attachments/assets/fa07ea03-f5c7-409c-b06b-63a06931bd2d" alt="drawing" width="250"/> This is because I haven't signed the executable, but there is nothing malicious about it. Click on "More info", then "Run anyway" to bypass the warning.
3) When the app finishes loading, click on the "Mirror Map" button on the right hand side.
4) Choose the appropriate mirroring settings (see previous section for explanation of these), then export the map and test it in-game

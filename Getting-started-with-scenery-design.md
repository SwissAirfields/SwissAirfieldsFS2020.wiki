This is a description of my workflow when creating airfields in the MSFS-SDK. As I'm no professional scenery developer this might not be the best workflow, but it's what I've learned in the past months creating a handful of airfields for the "Swiss Airfields" scenery package. I hope somebody might find it useful.

## Getting set up and general topics
### Enter developer mode / install SDK
1. In the Simulator bring up the options menu and switch on "developer mode" in the general >> developer section. This should bring up a menu bar at the top of the screen. You can always leave developer mode by switching it off in the same place in the menu or simply "Exit [DevMode]" from the menu bar.
2. In the menu bar under "help" there is a menu item that lets you download the installer for the SDK. I think for simple scenery design tasks this is optional. It contains mainly (sparse) documentation, samples and plugins/materials for 3ds max and Blender.

### Familiarize yourself with the developer camera
* Start a free flight, get parked somewhere handy and enter pause/active pause. Then start the developer camera from the menu bar.
* Use the following controls to steer the camera:
    * WASD to move the camera in the horizontal plane
    * Alt + Mouse to Pan/Orbit the camera
    * Mousewheel to move the camera forward/backward on the axis where it's pointing. Use this to change the camera's height when it is pointing downwards.

There are more controls, but I find these get you very far. In fact I get so used to them that I keep trying to use them in Google Maps/GIS browsers when switching back and forth between them and the sim.

The WASD controls get reversed once you look down past vertical. This is quite annoying and I think the only remedy is to look back up a bit. Once you have objects placed and selected you notice when you go past vertical when the gizmo-arrows flip around.

### Setting up a new scenery project
For this task I refer you to this [Tutorial](https://drive.google.com/file/d/1PCzBnFKNLix-i2YC7mUxtPAnxoCsN0cC/view).

Luckily, if you want to work on the Swiss Airfields you won't have to deal with this.

### Downloading/cloning the "Swiss Airfields" source
If you're familiar with GIT you know what to do - go right ahead.

If you're not familiar with GIT, this might not be the time to learn it. Download the newest source as a zip-file from the "code" page on this Github repository. Unpack it into a location of your fancy.

### Folder structure
The repository contains the following folders:
* Models (3ds models for markers etc.)
* Project (Everything to do with the developer mode)
    * PackageDefinitions (metadata of the package and a thumbnail image)
    * PackageSources (the sources of the scenery as created in the developer mode)
    * Packages (the output folder for the scenery after the build process)
    * _PackageInt (temporary files created during the build process. Not included in the repository)

In general the build process processes the source folder and generates the output folder. BUT: There are a few files (see  Services/LivingWorld) that must be manually created in the output folder. A build process must be started afterwards so that these files get included in the "layout.json" file. Extra danger: These files get deleted on a "clean" or even when you press the wrong build button. So keep a copy of these files (or commit them before building).

### Opening the project/project structure
1. Click on "Open Project..." in the menu bar and open the file SwissAirfieldProject.xml out of the project root folder. This opens the "project editor" and the "inspector".
2. In the project editor extend the only node (sc-airport-swiss-airfields). The next level shows the "asset packages". There are asset packages for each airfield, one for materials, one for common custom models "assets" and one for each SimObject (the landing tees).
3. Highlight one of the airfields (ideally the one you're parked at) and click on the "Load in Editor" button in the inspector window. Apart from loading the actual airfield data this brings up a lot of extra windows.
4. Arrange the windows, dock them along the sides, then click on "save settings" in the main menu.
5. Ready to edit

### Additional Software/Tools
* 3d Modeling: I used 3ds max. Blender is also supported (and free). The MSFS SDK installs plugins for exporting models in gltf-format and FS-specific materials. The materials never showed up in 3ds max for me. But the exported models seem to work anyway just using normal 3ds materials. I wouldn't start any extensive modeling before solving this though.
* Good text editor of your choice (I use notepad++)
* Image editor (Gimp, Photoshop...). For creating custom markings and textures. When creating the composite texture map for the ski tracks on the glacier strips I found Gimp had superior capabilities in rearranging the color channels.
* Bump map to normal map converter ([online tool](https://cpetry.github.io/NormalMap-Online/)) - I used the normal maps for the ski tracks but there might be other uses. The bump map approach seems good enough for the ski tracks. I know nothing about the more sophisticated ways to create better quality normal maps.



 
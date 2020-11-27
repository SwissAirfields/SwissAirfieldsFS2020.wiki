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
## 1. Create an Asset Group
For normal one airport one package editing refer to this [tutorial](https://drive.google.com/file/d/1PCzBnFKNLix-i2YC7mUxtPAnxoCsN0cC/view).

In the context of the swiss airfields package I prefer to just edit the PackageDefinitions/sc-airport-swiss-airfields.xml. Duplicate an existing asset group block and adjust its name and path (I started this habit at a time when the simulator regularly used to crash when adding an asset group).

Also create the respective subfolder in the PackageSources-folder.

Then open the project in developer mode. And load the asset group into the editor.

## 2. Create a perimeter polygon
This polygon encloses the airfield. Not sure what the exact purpose is of this, but it seems to be common practice.

* Choose object type "polygon" in the objects window, then click on "Add". 
* Create the corners of the polygon by Ctrl-clicking on the ground. 
* Finish the polygon by double-clicking on the ground.
* Corners can be moved around later
* Corners can be added or removed using the context menu of the polygon on the ground (with the polygon selected)
* In the properties window adjust the settings of the polygon:
    * Exclude buildings - for an airport polygon this is usually "exclude all"
    * Vegetation - if there are trees in the airport area they can be removed by setting vegetation scale and density to 0.
    * Select "airport area" and choose a size
* Once the polygon is done it should be locked in position using its context menu (this polygon often gets accidentally selected)
* Save the polygon using the "save scenery" button. The polygons go into a separate file (actually a set of files with different extensions) from the rest of the scenery. I call the file <ICAO>-perimeter - even though other polygons go into it as well.



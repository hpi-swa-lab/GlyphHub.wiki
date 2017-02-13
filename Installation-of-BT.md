* Clone the stuff, make sure you got VMMaker (installed and setup)[https://github.com/HPI-SWA-Lab/BP2016H1/wiki/How-to-make-a-Plugin-on-Linux]
* Download [Animations zip](https://github.com/hpi-swa/animations)
* Unzip, add filetree repository to `animations/repository` folder, load Animations package
* Create new "AnimMorphicProject" in Squeak
* Load `Bootstrap` package from our repo
* Open VMMaker (`VMMakerTool openInWorld`) and build the PangoPlugin plugin
* Go into `$REPO/PangoPlugin/unix` and run `make`
### Installation Procedure

* Clone the stuff
* Make sure you got VMMaker (installed and setup)[https://github.com/HPI-SWA-Lab/BP2016H1/wiki/How-to-make-a-Plugin-on-Linux]
* Make sure you got `sudo apt install libpangocairo-1.0-0:i386 libpango1.0-dev:i386` installed
* Download [Animations zip](https://github.com/hpi-swa/animations)
* Unzip, add filetree repository to `animations/repository` folder, load Animations package
* Create new "AnimMorphicProject" in Squeak (via `Squeak Main Menu > Projects > New > AnimMorphicProject`)
* Load `Bootstrap` package from our repo
* Open VMMaker (`VMMakerTool openInWorld`) and build the PangoPlugin plugin
* Verify that your file structure fits with the recommended one or open the Makefile in the next step and adapt the two paths at the top
* Go into `$REPO/PangoPlugin/unix` and run `make symlink && make`

### Recommended file structure setup:
```
squeak
+ opensmalltalk-vm
+ Squeak-123123
  + shared
    + BP2016H1
```
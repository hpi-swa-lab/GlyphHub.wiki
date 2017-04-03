## Server Component

Make sure you got `pip3 python3` installed. Switch to the `server/` sub-directory and run `pip3 install -r requirements.txt`, then run `python3 run.py`.

## Bootstrap Framework

### Installation Procedure

* Make sure you got `sudo apt install libpangocairo-1.0-0:i386` installed.
* Clone the stuff. Make sure to also pull submodules, otherwise you don't get to have icons.
* Download [Animations zip](https://github.com/hpi-swa/animations)
* Unzip, add filetree repository to `animations/repository` folder, load Animations package
* Create new "AnimMorphicProject" in Squeak (via `Squeak Main Menu > Projects > New > AnimMorphicProject`)
* Load `Bootstrap` package from our repo
* Install the pango plugin via one of the two ways below

##### Setup for Building

* Make sure you got VMMaker [installed and setup](https://github.com/HPI-SWA-Lab/BP2016H1/wiki/How-to-make-a-Plugin-on-Linux)
* Make sure you got `sudo apt install libpango1.0-dev:i386 libcairo2-dev:i386 libglib2.0-dev:i386` installed
* Verify that your file structure fits with the recommended one or open the Makefile from the last step and adapt the two paths at the top (ideally by overriding via envorinment vars)
* Open VMMaker (`VMMakerTool openInWorld`) and build the PangoPlugin plugin, sample paths:
  - `Path to platforms`: `/home/tom/squeak/opensmalltalk-vm/platforms`
  - `Platform name`: `unix`
  - `Path to generated`: `/home/tom/squeak/opensmalltalk-vm/src`
  - Drag and drop Bootstrap from the leftmost to the rightmost column
  - Press `External Plugins` at the top
* Go into `$REPO/PangoPlugin/unix` and run `make symlink && make`

##### Setup for lazy people
* Go into `$REPO/PangoPlugin/unix` and run `cp PangoPlugin ../../../../bin`

### Trying it out
Check out the AAAAAAA class.

### Recommended file structure setup:
```
squeak
+ opensmalltalk-vm
+ Squeak-123123
  + shared
    + BP2016H1
```
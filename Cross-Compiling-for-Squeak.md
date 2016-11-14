To compile 32bit plugins for squeak on a 64bit system, you either need to install all the corresponding *-dev:i386 packages or create a 32bit chroot build environment.

The first option is easy, literally a simple e.g. "sudo apt install libopencv-dev:i386", however in particular for opencv this will fail on a 64bit system as not all dependencies of opencv offer compatible package versions for cross compilation. 

For the second option, follow this guide to create a chroot environment: [http://hypernephelist.com/2015/03/09/cross-compilation-made-easy-on-ubuntu-with-sbuild.html](http://hypernephelist.com/2015/03/09/cross-compilation-made-easy-on-ubuntu-with-sbuild.html)
* As arch pick `--arch=i386 xenial` instead of `armhf vivid`.
* Afterwards, essentially clone our repo and opensmalltalk-vm into `/var/lib/sbuild/build/` and follow the guide on compiling plugins (don't forget to adapt the paths)
* If using the included Makefiles, the last compilation step (copying the binary into the squeak bin dir) will fail. The chroot environment can't write to the host system, so you'll need to manually copy the resulting binary to your squeak's bin directory.
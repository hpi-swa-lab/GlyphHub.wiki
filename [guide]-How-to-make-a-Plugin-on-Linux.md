1. Download a recent squeak image.
2. Clone `git clone http://www.github.com/OpenSmalltalk/opensmalltalk-vm`.

Note: If the OpenSmalltalkVM version is newer than your VM version, this guide will not work. For compatibility with the VM we use at the moment, run `git checkout 	cf15ce9a304905918f4e28e762e570b05f3cabf7`

3. Copy the stuff at the bottom into a workspace and run it.
4. Run `VMMakerTool openInWorld`.
5. Select path-to-the-repo/opensmalltalk-vm/platforms as "Path to platform Code"
6. Enter `unix` as "Platform Name"
7. Select path-to-the-repo/opensmalltalk-vm/src as "Path to generated ..."
8. Build a Plugin class
9. Refresh list in VMMaker
10. Drag your Plugin Class and drop into "External Plugins".
11. Create folder `platforms/unix/plugins/PluginName` containing PluginName.c
12. Create folder `platforms/Cross/plugins/PluginName` containing PluginName.h
13. Run `apt install uuid-dev libcairo2-dev libpango1.0-dev libc6-dev-i386`
14. `cd build.linux64x64/squeak.cog.spur/build` and `./mvm`. Once it errors or exits, continue.
15. Press Generate External Plugins
16. `gcc -m32 src/plugins/PluginName/PluginName.c platforms/unix/plugins/PluginName/PluginNamePlugin.c -I"./platforms/Cross/vm/" -I"./platforms/Cross/plugins/PluginName/" -I"./platforms/unix/vm/" -I"./src/vm/" -I./build.linux64x64/squeak.cog.spur/build/ -DLSB_FIRST=1 -shared -fPIC -o ../path-to-your-squeak-image/bin/PluginName`

For updates: `Smalltalk unloadModule: 'PluginName'`


* `src/`: generated C files
* `platforms/`: hand-written C Code
* `platforms/Cross/plugins`: header of your plugin
* `platforms/{win32,unix}/plugins`: sources of your plugin

## Stuff at the bottom
```
manifest := #(	('http://source.squeak.org/FFI'					1	('FFI-Pools' 'FFI-Kernel'))
				('http://source.squeak.org/VMMaker'				6	('Balloon-Engine-Pools' 'BytecodeSets.spur' 'VMMaker.oscog' 'CogCompatibility' 'Cog' 'CogTools' 'ImageFormat'))
				('http://ss3.gemstone.com/ss/MethodMassage'		3	('MethodMassage' 'MethodMassageCompatibility'))
				('http://www.squeaksource.com/AioPlugin'		7	('VMConstruction-Plugins-AioPlugin'))
				('http://www.squeaksource.com/Alien'			0	('Alien'))
				"('http://www.squeaksource.com/FreeTypePlus'	5	('FreeType')) can't load this.  it is toxic to Squeak 4.5"
				('http://www.squeaksource.com/FreetypePlugin'	8	('Freetype-Plugin'))
				('http://www.squeaksource.com/OSProcess'		4	('OSProcess'))
				('http://www.squeaksource.com/OSProcessPlugin'	9	('VMConstruction-Plugins-OSProcessPlugin.oscog'))
				('http://www.squeaksource.com/rb'				5	('AST-Core' 'AST-Semantic' 'AST-Tests-Core' 'AST-Tests-Semantic' 'Refactoring-Changes' 'Refactoring-Core' 'Refactoring-Environment' 'Refactoring-Tests-Changes' 'Refactoring-Tests-Core' 'Refactoring-Tests-Environment'))
				('http://www.squeaksource.com/Speech'			2	('SharedPool-Speech' ))
				('http://www.squeaksource.com/XDCP'				9	('VMConstruction-Plugins-XDisplayControlPlugin' ))
				('http://www.squeaksource.com/Balloon3D'		9	('Balloon3D-Constants' 'Balloon3D-Plugins'  ))
				('http://www.squeaksource.com/Cryptography'		9	('CryptographyPlugins'  ))
				).

load := (manifest collect:
				[:tuple|
				[:path :order :packages| | repository |
				repository := MCHttpRepository
								location: path
								user: 'squeak'
								password: 'squeak'.
				MCRepositoryGroup default addRepository: repository.
				{repository. order. packages}] valueWithArguments: tuple])
			sort: [:a :b| a second <= b second].

load do:
	[:tuple|
	 [:repository :order :packages|
	  packages do:
		[:package| | latestVersion |
		"We need to filter-out branches of unbranched packages."
		latestVersion := (repository versionNamesForPackageNamed: package) detect:
							[:versionName| (versionName at: package size + 1) = $-].
		[| version |
		version := ((MCCacheRepository default includesVersionNamed: latestVersion)
					ifTrue: [MCCacheRepository default]
					ifFalse: [repository]) versionNamed: latestVersion.
		 version load.
		 version workingCopy repositoryGroup addRepository: repository]
			on: Warning
			do: [:ex|
				((ex messageText beginsWith: 'This package depends on the following classes')
				 or: [ex messageText beginsWith: 'About to serialize an empty diffy version.']) ifFalse:
					[ex pass].
				ex resume]]]
		valueWithArguments: tuple]
```
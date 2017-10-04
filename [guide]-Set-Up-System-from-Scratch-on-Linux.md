**Step 1:** Get a [Squeak Image](http://squeak.org/downloads/)

**Step 2:** Clone Repository and put it in the `shared` folder of your image

**Step 3: Starting Squeak for the first time**   
In your Squeak folder run `chmod +x squeak.sh` to make the file executable  

Run `sudo apt install libgl1-mesa-glx-lts-utopic:i386 libxext6:i386 libsm6:i386 libice6:i386 lib32stdc++6 lib32gcc1` to install the 32bit libraries  

**Step 4: Set Up Squeak**  
**4.1** Install filetree for Monticello by running the following command in a Workspace in Squeak
```
Installer ss3
    project: 'FileTree';
    install: 'ConfigurationOfFileTree'.
((Smalltalk at: #ConfigurationOfFileTree) project version: #'stable') load.
```  
**4.2** Install JSON by adding this repository to Monticello   
```
MCHttpRepository
    location: 'http://www.squeaksource.com/JSON'
    user: ''
    password: ''
```
Or Running:
```
Installer ss project: 'JSON'; addPackage: 'JSON'; install
```

**4.3** Install Pango  
Run `sudo apt install libpangocairo-1.0-0:i386` to install 32bit Pango  
Go into `$REPO/PangoPlugin/unix` and run `cp PangoPlugin ../../../../bin`  

**4.4** Clone the submodules by running `git submodule update --init`  
 
**4.5** Add `$REPO/packages` to your image via filetree  
**Do not load the PlugIn packages, unless you want to build the plug ins.** If you do want to build the plug ins, follow [this installation guide](https://github.com/HPI-SWA-Lab/BP2016H1/wiki/%5Bguide%5D-How-to-make-a-Plugin-on-Linux) and then [this one](https://github.com/HPI-SWA-Lab/BP2016H1/wiki/%5Bguide%5D-Install-Bootstrap-Pango-Plug-In-for-Building) for BootstrapPlugin in particular.

**Step 5:** Set-Up Python3 Server   
**5.1** Install cmake, pip3 and python3: `sudo apt install cmake python3-pip python3 libffi-dev`     
**5.2** Anywhere, run `git clone -b master git://github.com/libgit2/libgit2.git && cd libgit2 && mkdir build && cd build && cmake .. && make && sudo make install && sudo ldconfig`    
**5.3** In `BP2016H1` run `pip3 install -r requirements.txt` (to get eve and eve-sqlalchemy etc)   
**5.4** Run `sudo apt install libfreetype6-dev libharfbuzz-dev`   
**5.5** Run `python3 setup.py install --user`  
**5.6** Create your own config by running `cp config/config.py.dist config/config.py`  
**5.7** Change the secret key in your `config.py`

#### You can now start the server by running `./frt_server.py`

**Nice to have**  
* [[Useful Repositories| [guide] Useful Repositories]]
* In your image under `Apps` you can find the *Preference Browser* and the *Preference Wizard*
* Install `httpie` to manually send requests to the server
* Run this to get OCompletion:
```
(Installer ss project: 'OCompletion') install: 'Ocompletion'.
(Installer ss project: 'OCompletion') install: 'OcompletionSqueakCompatibility'.
(Smalltalk at: #ECToolSet) register. 
(Smalltalk at: #ToolSet) default: (Smalltalk at: #ECToolSet).
```
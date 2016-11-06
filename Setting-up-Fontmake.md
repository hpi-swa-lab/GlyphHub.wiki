Make sure that `python` and `python-pip` are installed.

In your squeak's `shared` folder:  
(checkout https://github.com/googlei18n/fontmake for details)

```
git clone git@github.com:googlei18n/fontmake.git
cd fontmake
pip install -r requirements.txt
pip install -e .
```

Now, to compile a UFO file into an OTF file run:
```
fontmake -u ../open-baskerville/OpenBaskerville.ufo -o otf"
```


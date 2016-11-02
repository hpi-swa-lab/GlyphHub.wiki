Make sure that `python` and `python-pip` are installed.

In your squeak's `shared` folder:  
(checkout https://github.com/googlei18n/fontmake for details)

```
git@github.com:googlei18n/fontmake.git
python -m pip install --user virtualenv
python -m virtualenv env
source env/bin/activate
pip install -r requirements.txt
pip install -e .
deactivate
```

To now compile an UFO file into an OTF in a single command run:
```
/bin/bash -c "source env/bin/activate; fontmake -u ../open-baskerville/OpenBaskerville.ufo -o otf; deactivate"
```


## Installation

BiSCoT comes in the form of a Python3 script with some Python and software dependencies. In order to run it correctly, you will need :
- Python 3 (tested with Python 3.6)
- virtualenv (bundled with Python, starting from Python 3.5)
- the Biopython and Argparse python modules (both installed automatically with BiSCoT)
- the BLAT aligner (BiSCoT was tested with the [v36](https://hgwdev.gi.ucsc.edu/~kent/src/blatSrc36.zip "BLAT v36") version of BLAT)

First, clone this github repository :<br>
`git clone https://github.com/institut-de-genomique/biscot.git`<br>

Then, move to the downloaded repository, create a virtualenv and install BiSCoT and its Python dependencies :<br>
```
cd biscot
virtualenv venv
source venv/bin/activate
python setup.py install
python setup.py clean
```
When you're done with using BiSCoT and you want to leave the virtualenv, simply type :
```
deactivate
```
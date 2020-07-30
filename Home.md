# Welcome to the MIDAS wiki!
MIDAS allows for reduction of Near-Field and Far-Field High Energy Diffraction Data to obtain microstructural information. MIDAS can be run both locally and on a HPC server. All required packages are downloaded automatically during installation.
# Installation
MIDAS has hard-coded paths, requiring it to be installed in the `${USER.HOME}/opt` directory. The following steps may be followed for installation (steps in parentheses are optional):

`(mkdir opt;) cd ~/opt`

`git clone https://github.com/marinerhemant/MIDAS.git`

`cd MIDAS/FF_HEDM`

`make MACHINE_NAME`

`cd ../NF_HEDM`

`make MACHINE_NAME`

`cd ../TOMO`

`make all`

**_MACHINE_NAME_** can be __local__ or one of the servers.

# Execution

**FF Stitching manual**: [FF-HEDM including stitching](https://docs.google.com/document/d/1HIOPRtc-_J9Yxi8kHWn5cmDVWpN4WXLSjnbWYkAx90Y/edit?usp=sharing)

**FF GrainTracking manual**: [FF-Tracking](https://docs.google.com/document/d/1JTPqxML0ReeFXcyuHeygIErdhC6Cfj-9tgBkoh39MfI/edit?usp=sharing)

**NF manual**: [NF-HEDM](https://docs.google.com/document/d/1zAYMxbHKg3H1SN5o7Zkhzp2MfVV-8CChgYF0NLTOISg/edit?usp=sharing)

**FF DL Trial**: Once MIDAS is installed in ~/opt/MIDAS using (local), ~/opt/MIDAS/utils/DL2FF.py code can be used to run an example analysis. Only variables are peaksFN, paramFile and nCPUs to use.

**Find missing grains FF-seeding for NF**: [Seeding](https://docs.google.com/document/d/1PKeW8sVJ7TzJ5JPJNRQ67MpMVxtp-B2G7MCIlF_IwhU/edit?usp=sharing)

**HDF files generation**: [HDF](https://docs.google.com/document/d/12-6uqauvKnBepWdgT0q3qE0h9x8PNuavHHpfEQo4mI4/edit?usp=sharing)

**FF Integration Manual**: [WAXS-Integration](https://docs.google.com/document/d/1Vq5K6FDbTnhRYlUZ0QARLsdN60ms-AXjdAWinf2PyRw/edit?usp=sharing)
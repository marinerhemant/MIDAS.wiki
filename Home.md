# Welcome to the MIDAS wiki!

This is all deprecated. Go to the MIDAS homepage and manuals directory to see latest manuals etc.


MIDAS allows for reduction of Near-Field and Far-Field High Energy Diffraction Data to obtain microstructural information. MIDAS can be run both locally and on a HPC server. All required packages are downloaded automatically during installation.
# Installation

To install on MACOS: go to [MAC (ARM) Install](https://github.com/marinerhemant/MIDAS/wiki/MAC-(ARM)-Install) and follow instructions before continuing.


MIDAS has hard-coded paths, requiring it to be installed in the `${USER.HOME}/opt` directory. The following steps may be followed for installation (steps in parentheses are optional):

`(mkdir opt;) cd ~/opt`

`git clone https://github.com/marinerhemant/MIDAS.git`

`cd MIDAS/FF_HEDM`

`pip install -r requirements.txt`

`make local`

`cd ../NF_HEDM`

`make local`

`cd ../TOMO`

`make all`

In case it hangs during compilation of external libraries, run `make clean` and then try `make local` again.

# Execution

**TEST FF**: Go to the `~/opt/MIDAS/FF_HEDM/Example` folder and first generate a simulated data. To do this (minimum RAM size 20 GB) using the following command:

`~/opt/MIDAS/FF_HEDM/bin/ForwardSimulationCompressed Parameters.txt`

In case of missing libraries error, run `source ~/.MIDAS/paths` to locate the libraries.

Then generate the input file required to run a reconstruction using the following command:

`python ~/opt/MIDAS/utils/ffGenerateZip.py -resultFolder . -paramFN Parameters.txt -dataFN Au_FF_000001_pf_scanNr_0.zip`

Then run the reconstruction using the following command:

`python ~/opt/MIDAS/FF_HEDM/v7/ff_MIDAS.py -dataFN Au_FF_000001_pf_scanNr_0.zip.analysis.MIDAS.zip -nCPUs 50 -convertFiles 0`

Use as many CPU cores as you want. This will run locally and save the results in a subfolder named **LayerNr_1**. You can compare your results to example results in `~/opt/MIDAS/FF_HEDM/Example/GrainsReconstructed.csv`


***The following might not work!!!***

**FF Stitching manual**: [FF-HEDM including stitching](https://docs.google.com/document/d/1HIOPRtc-_J9Yxi8kHWn5cmDVWpN4WXLSjnbWYkAx90Y/edit?usp=sharing)

**FF GrainTracking manual**: [FF-Tracking](https://docs.google.com/document/d/1JTPqxML0ReeFXcyuHeygIErdhC6Cfj-9tgBkoh39MfI/edit?usp=sharing)

**NF manual**: [NF-HEDM](https://docs.google.com/document/d/1zAYMxbHKg3H1SN5o7Zkhzp2MfVV-8CChgYF0NLTOISg/edit?usp=sharing)

**FF DL Trial**: Once MIDAS is installed in ~/opt/MIDAS using (local), ~/opt/MIDAS/utils/DL2FF.py code can be used to run an example analysis. Only variables are peaksFN, paramFile and nCPUs to use.

**Find missing grains FF-seeding for NF**: [Seeding](https://docs.google.com/document/d/1PKeW8sVJ7TzJ5JPJNRQ67MpMVxtp-B2G7MCIlF_IwhU/edit?usp=sharing)

**HDF files generation**: [HDF](https://docs.google.com/document/d/12-6uqauvKnBepWdgT0q3qE0h9x8PNuavHHpfEQo4mI4/edit?usp=sharing)

**FF Integration Manual**: [WAXS-Integration](https://docs.google.com/document/d/1Vq5K6FDbTnhRYlUZ0QARLsdN60ms-AXjdAWinf2PyRw/edit?usp=sharing)
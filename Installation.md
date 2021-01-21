The pipeline works with **python3** (we suggest using **(ana)conda** (https://www.anaconda.com/) to set-up a dedicated environment
and requires:
* **nipype** (>=1.0.1dev) (`pip install https://github.com/nipy/nipype/archive/master.zip`)
* **niflow** necessary with later `nipype` versions (`pip install niflow-nipype1-workflows`)
* **pandas**
* **numpy** 
* **FSL** (>=5.0.1)
* **Freesurfer** (>=5.3.0)
* **AFNI** (>=2011_12_21_1014)
* **ANTS** (>=??) *Not sure this is still needed*     

Older versions may also work but are not tested.

For the installation, clone [this](https://github.com/VisionandCognition/NHP-BIDS/) repository:

    $ git clone https://github.com/VisionandCognition/NHP-BIDS.git
    
and add these lines to your ``~.bashrc`` :

```
export PATH="/home/<username>/NHP-BIDS/code:$PATH"
export PATH="/home/<username>/NHP-BIDS/code/subcode:$PATH"
export PATH="/home/<username>/NHP-BIDS/code/mc:$PATH"
export PYTHONPATH="/home/<username>/NHP-BIDS/code:$PYTHONPATH"
``` 

**Only on LISA** (`lisa.surfsara.nl`) you also need to create links to the data directories:

    $ ln -s /project/cortalg/NHP-BIDS/sourcedata ~/NHP-BIDS/sourcedata
    $ ln -s /project/cortalg/NHP-BIDS/derivatives/ ~/NHP-BIDS/derivatives
    $ ln -s /project/cortalg/NHP-BIDS/workingdirs ~/NHP-BIDS/
    $ ln -s /project/cortalg/NHP-BIDS/manual-masks ~/NHP-BIDS/
    $ ln -s /project/cortalg/NHP-BIDS/scratch ~/NHP-BIDS/
    $ ln -s /project/cortalg/NHP-BIDS/sub-eddy ~/NHP-BIDS/
    $ ln -s /project/cortalg/NHP-BIDS/sub-danny ~/NHP-BIDS/
    $ ln -s /project/cortalg/NHP-BIDS/sub-<MONKEY> ~/NHP-BIDS/ # add more monkeys when necessary

(We suggest using a bash-script for clean initialization.)    

You should also make new files accessible to all 'cortalg' group members by adding this to ``~.bashrc`` :

```
umask u+rwx g+rwx
```

For a more comprehensive explanation of running analyses on LISA see https://github.com/VisionandCognition/Process-NHP-MRI/blob/master/docs/NHP-BIDS-on-Lisa.md
This page describes how to run the new DAQ software. 

**Turning on LV/HV**

    cd Acquisition/HvProg
    ./script_ht_on_12-lignes (leds sur cartes HT doivent devenir rouge)

**On CPU cards**

    cd /root/home/DAQ-VME/DAQ-VME-prod/latest/CPU
    source setup.sh
    ./acqui_flush inputs/input_12Cards.dat

**On PC**
    
    cd /home/lestand/DAQ-VME/DAQ-VME-prod/latest/PC
    source setup.sh
    ./visualisation2 data/prefix

**Turn off DPGA**
    
    sshCPU
    halt
    ssh -X lestand@clravirmpc06
    cd Acquisition/HvProg
    ./script_ht_off

Then wait that all leds on CPU card shining, then switch off everything

**Comments** 
- The software should do exactly the same thing as with the old method. Only the structure of the sotware and the way to run it changed.
- The acqui_flush executable now takes as input a text file (rather than the threshold).
- This input text file contains values of important parameters (threshold and many others). Take a look at it to see its syntax and the meaning of the parameters.
- **Eventually, users should be able to run this software and adapt it to their needs only by changing the input file, not the source code. If you see that some configuration is missing in the input file, please don't go inside the code to change it but tell me (busato@in2p3.fr) what it is and I'll produce a new version of the software. The ultimate goal is really to be able to do everything from the input file.** 
- **Attention** : les softs dans les repertoires DAQ-VME-prod de la CPU et du PC ne doivent pas etre changes. S'il y a des changements a faire avant de lancer une production, alors il faut :
      1. Faire les changements necessaires dans les softs qui se trouvent dans les repertoires DAQ-VME-dev de la CPU et du PC
      2. Commiter les changements (ca a pour effet d'updater le trunk)
      3. Creer un nouveau tag (en pensant bien a incrementer le numero du tag de une unite par rapport a la derniere version taggee)
      4. Faire un checkout des tags dans les repertoires DAQ-VME-prod
      5. Lancer la prod avec ces tags

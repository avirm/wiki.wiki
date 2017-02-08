- Pour Nice:

    - Pilotage HV sur laptop

    - Injecter sinusoide sur une des voies sans data pour voir si mon soft DAQ march

    - Faire backup donnees sur disque dur

    - tourner DAQ en deconnectant le PC du web 

    - Maybe do not apply the isWritable criterion and thus the threshold on the CPU side to the clustersWoData pulses.

    - Ajouter dans monitoring plot avec RF a la Arnaud

    - plot reference

    - tagger softs

- Etudes/modifications a faire :

    - developper formalisme temps mort non-extensible au cas d'un melange

    - faire CTR a l'oscillo avec blocs GANIL

    - implement time over threshold and make correlation with amplitude/charge and with DOI (depth of interaction)

    - Analyse pulse signal vs bruit de fond

    - Faire analyse bruit sur front de monte

    - tester resolution PMT avec banc test Magali avec diode

    - compare leading edge of pulses (after having normalized to the same amplitude) to have an idea on how statistical fluctuations on the leading edge can affect the time resolution

    - check time resolution looking at pulse from LYSO+PMT at scope with source

    - look at CRT per pair of line

- DAQ:

    - developments:
     
        - Dans TTree qui est produit par DAQ, faire slice de taille 999 plutot que array

        - Ajouter valeur firmware ASMs et blond dans socket et header fichier binaire

        - CRT -> CTR

        - ajouter possibilite d'enregistrer plots a la fin du run ?

        - ajouter possibilite d'avoir une borne superieure en plus de la borne inferieure pour selectionner les pulses de signal (donc plutot que d'avoir un seul -sigthres comme ci-dessus, faire en sorte d'avoir un -sigthreslow et un -sigthreshigh)

        - setup database for pedestals (and other stuff later) 

        - dump HV value to csv file for each run

        - pedestals : median rather than average (to be less sensitive to outliers)

        - histos piedestaux

        - change font (check on windows)

        - godoc issue -> move to github ?

    - other studies:

        - comment connaitre temps total dont fraction passee a attendre quelque chose du socket

        - profiling w/ go

- Other:

    - voir alexandre pour site web


 

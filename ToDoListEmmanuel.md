- Physique : plots et etudes

    - look at CRT per pair of line

    - Analyse pulse signal vs bruit de fond

    - implement time over threshold and make correlation with amplitude/charge and with DOI (depth of interaction)

    - pedestals : median rather than average (to be less sensitive to outliers)

- DAQ:

    - developments:
     
        - Dans TTree qui est produit par DAQ, faire slice de taille 999 plutot que array

        - Ajouter valeur firmware ASMs et blond dans socket et header fichier binaire

        - CRT -> CTR

        - ajouter possibilite d'enregistrer plots a la fin du run ?

        - ajouter possibilite d'avoir une borne superieure en plus de la borne inferieure pour selectionner les pulses de signal (donc plutot que d'avoir un seul -sigthres comme ci-dessus, faire en sorte d'avoir un -sigthreslow et un -sigthreshigh)

        - setup database for pedestals (and other stuff later) 

        - dump HV value to csv file for each run

        - histos piedestaux

    - other studies:

        - comment connaitre temps total dont fraction passee a attendre quelque chose du socket

        - profiling w/ go

- Other:

    - voir alexandre pour site web


 

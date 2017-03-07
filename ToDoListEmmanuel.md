- Pour Nice:

    - plot reference


- Physique : plots et etudes

    - Faire meme travail de fit sur distrib Z MAR

    - Plots stabilite (pedestal + calib energy)

    - seuil d'activite avec OTH
    
    - Plot roofit : essayer de virer barre erreur data et de mettre barre erreur prediction

    - Average trig.rate vs coinc window

    - Stocker duree run dans TTree

    - Ajouter duree du run dans texte sur plot

    - look at CRT per pair of line

    - Analyse pulse signal vs bruit de fond

    - implement time over threshold and make correlation with amplitude/charge and with DOI (depth of interaction)

    - Faire analyse bruit sur front de monte

    - compare leading edge of pulses (after having normalized to the same amplitude) to have an idea on how statistical fluctuations on the leading edge can affect the time resolution

    - pedestals : median rather than average (to be less sensitive to outliers)

- DAQ:

    - Monitoring : 

        - Ajouter dans monitoring plot avec RF a la Arnaud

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


 

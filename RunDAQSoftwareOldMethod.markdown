This page contains technical informations about the DPGA DAQ software.

**Pour se connecter sur PC d'acquisition :** 

    ssh -X lestand@clravirmpc06

**Pour se connecter sur carte CPU (depuis PC d'acquisition) :**

    ssh -X root@192.168.100.11

**Pour mettre en marche DPGA :**

1. Allumer chassis DAQ avec CPU/blond/ASM (attention : avant de l'éteindre il faut faire un halt sur le pc et attendre que toutes les leds soient allumees)

2. Allumer chassis HT

3. Allumer BT (réglages : 5V, 2.5A)

4. Lancer HT sur PC d'acquisition 

        ssh -X lestand@clravirmpc06
        cd Acquisition/HvProg
        ./script_ht_on_12-lignes (leds sur cartes HT doivent devenir rouge)

**Pour arrêter DPGA :** 

1. Arrêter carte CPU

        ssh -X root@192.168.100.11
        halt

2. Arrêter HT

        ssh -X lestand@clravirmpc06
        cd Acquisition/HvProg
        ./script_ht_off
 
3. Attendre que toutes les leds sur carte CPU soient allumées
4. Eteindre chassis DAQ
5. Eteindre chassis HT
6. Eteindre BT

**Pour lancer acquisition :**

    ssh -X root@192.168.100.11
    cd /home/ACQ_DRS/acqui_four_boards/ACQ-VME-CPU

adapter glob_init.h en fonction de ses besoins puis

    make clean
    make
    ./acqui_flush valeur_seuil

apres cela, ca affiche "Wait for client ...", ce qui signifie qu'il attend visualisation2 qui s'exécute sur PC d'acquisition

    ssh lestand@clravirmpc06
    cd /Acquisition/ACQ-PC
    ./visualisation2 data_test/prefix
    page 1 (montre les amplitudes vs temps pour carte ASM 1)
    page 2 (montre les amplitudes vs temps pour carte ASM 2)
    histo (pour voir spectre piedestal)
    wave pour revenir sur visualisation precedente (amplitude vs temps)

    Ctrl-C pour arrêter exécution dans CPU et PC (ordre n'importe pas)
 
Remarques : 
1. En run piedestal, ca enregistre un piedestal par capacite 
2. Dans fichier output binaire : toutes les valeurs d'amplitude pour toutes les capacités et tous les événements sont stockées
3. Dans fichier root : on stocke que moyenne sur les événements 
4. valeur_seuil donné à acqui_flush correspond au seuil sur l'amplitude au dessus duquel on doit être pour que les données soient envoyées de la carte CPU au PC (au moins un canal doit être au dessus). Elle est définie uniquement au niveau de la carte CPU et n'affecte pas la carte ASM. Les valeurs possibles sont :
  - valeur_seuil=100 pour piedestal
  - valeur_seuil=800 pour vraies donnees

**Pour analyser fichier d'output binaire :**
   
 - Fichier output binaire à le format suivant : data_test/prefix_...date....bin. 
 - Ce fichier peut etre lu par le programme GHex (lecture en hexadecimal)
 - Pour le convertir en fichier root (sur PC d'acquisition) : 

        cd Analyse    
        make
        ./PDST_Maker nom_fichier_binaire(sans .bin) 

    Ceci produit un fichier d'output root : PDST.root.

    Ce fichier root est appelé par programme d'analyse des donnees pour faire soustraction du piedestal.

    Remarque : l'analyse du fichier binaire par PDST_Maker se fait actuellement en deux passes 
    1. une premiere avec un nb d'evts tres grand pour connaitre le nb d'evt reel 
    2. une deuxieme passe avec le nb d'evt reel déterminé lors de la première passe
     
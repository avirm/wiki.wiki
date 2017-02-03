This page contains instructions to run the test bench DAQ software
==================================================================

  * Test bench layout: [here](https://gitlab.in2p3.fr/avirm/Docs/blob/master/TestBenchLayout/TBlayout.png)

  * Comptes:

    Compte laptop clrppseport03 : daq2

    Password pour compte daq2 : daq

    Password root : Nomade-Lpc

Pour lancer la DAQ, effectuer les etapes suivantes :
====================================================

1. Ouvrir chromium (cliquer sur icone bleu dans barre de gauche)
----------------------------------------------------------------

2. Ouvrir 2 terminaux (le premier sert a se logger sur la carte CPU et a lancer acqui_flush et le deuxieme a lancer la partie PC du programme d'acquisition)
------------------------------------------------------------------------------------------

  * Dans premier terminal : 
  -------------------------

     > sshCPU

    Le password est: jvmeDAQ.

    Puis 

     > cd latest/CPU

     > source setup.sh

     > ./acqui_flush -i inputs/input_1Card.dat

     Pour passer de LYSO a BGO, il faut editer inputs/input_1Card.dat et mettre 

     > +Config BGO

     au lieu de 

     > +Config LYSO
  
  * Dans deuxieme terminal : 
  --------------------------

     > setuproot606

     > cd godaq/v?.? (ou v?.? est la derniere version installée)

    * Pour lancer un run il y a deux possibilites :
   
        - Possibilite 1

            > ./godaq -nobro -webad 127.0.0.1:5555 -n 20000 (-c "Commentaire")

        - Possibilite 2 

            > ./godaq -nobro -webad 127.0.0.1:5555

            puis taper 

            > stop 

            pour arreter run

        La premiere possibilite definit le nombre d'evenements a acquerir a l'avance avec l'option "-n" alors que la deuxieme attend que l'utilisateur donne l'instruction d'arreter le run avec la commande "stop" (si l'utilisateur ne donne jamais l'instruction d'arreter le run, le run s'arrete au bout de 1 000 000 evenenements)

    * Pour calculer calibration en tension :

        > ./runCalib.sh runXXX.bin

    * Pour prendre des runs avec calibration en tension appliquees:

        > ./godaq -nobro -webad 127.0.0.1:5555 -ped calib/pedestals.csv -tdo calib/timeDepOffsets.csv 

        ou (pour afficher plot CRT dans le cas d'un run PET)

        > ./godaq -nobro -webad 127.0.0.1:5555 -ped calib/pedestals.csv -tdo calib/timeDepOffsets.csv -pet 

        ou (pour afficher plot barycentres clusters dans le cas d'un run BGO)

        > ./godaq -nobro -webad 127.0.0.1:5555 -ped calib/pedestals.csv -tdo calib/timeDepOffsets.csv -bgo

3. Dans chromium, mettre comme url: http://127.0.0.1:5555
----------------------------------------------------------

Remarques :
===========

 - Il faut absolument laisser le laptop branche sur le secteur, sa batterie est morte

 - La connection avec la carte CPU se perd facilement lorsqu'on bouge le portable (le connecteur ethernet est tres sensible au mouvement). Si la connection est perdue, bouger un peu le cable ethernet bleu dans son connecteur (voire le debrancher puis le rebrancher) puis aller dans le menu reseau (les deux fleches tete-beche dans la barre en haut de l'ecran et cliquer sur "Rx prive carte CPU").

 - Les informations de base sur les runs sont stockees dans le fichier ~/godaq/runs/runs.csv

 - Il ne faut pas arreter les runs dont on veut garder les donnees avec Ctrl+C. On peut utiliser Ctrl+C mais uniquement pour des tests (le fichier ~/godaq/runs/runs.csv se sera pas update et le fichier binaire sera corrompu). 

 - Parmi les plots de monitoring il y en a plusieurs qui dependent d'un cut sur l'amplitude du pulse permettant de savoir s'il y a du signal ou non sur la voie (par exemple le plot de multiplicite, les deux premiers histos sous l'onglet "Occupancy and pulses" ou les distributions de charge sous l'onglet "Charge distribution"). Ce cut est par default a 800 (coups d'ADC). Pour le changer, il suffit de lancer godaq avec l'option -sigthres, par exemple comme ceci :

    > ./godaq -nobro -webad 127.0.0.1:5555 -sigthres 500

 - Le monitoring est rafraichit tous les 200 événements. Pour changer la fréquence de rafraichissement, il faut utiliser lancer godaq avec l'option -mf. Par exemple, pour avoir un rafraichissement tous les 300 événements :

    > ./godaq -nobro -webad 127.0.0.1:5555 -mf 300

 - Pour inspecter fichiers binaires :

    > bintool -i runXXX.bin -info

       Cette commande affiche le header du fichier binaire passe en argument. Ce header contient beaucoup d'informations importantes comme: le numero de run, les dates/heures de debut et de fin de run, les donnees lues, les donnees utilisees pour le trigger, l'equation de trigger, les versions de firmware des cartes ASM et Blonde, etc.

 - Pour faire une capture d'ecran, il faut ouvrir un terminal puis faire :

    > snapshot
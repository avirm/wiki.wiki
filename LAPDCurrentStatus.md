Quartets:

 - Quartet 200->203 (HV(4,10)) seems to be drifting down

HV cables replacement:

 - Cable for HV channel 5 has been replaced by a cable with the number 69 (the cable with 5 has been damaged and thus needed to be replaced)
 - Cable for HV channel 6 has been replaced by a cable with the number 68 (the cable with 6 has been damaged and thus needed to be replaced)

ASM board replacement:

   - Board 12 had a problem. It has been replaced. 

IP addresses:

 - CPU Card: 192.168.100.11 (eth1). In order to configure it, issue: ifconfig eth1 192.168.100.11
 - DAQ PC (clravirmpc06): 192.168.100.10 (eth1)
 - DAQ laptop: 192.168.100.10
 - Laptop HV: 192.168.100.9
 - Multiprise ethernet: 192.168.1.20 (pour se connecter dessus, taper sur le laptop DAQ ifconfig enp0s31f6 192.168.1.10). Ensuite, mettre ubnt comme login et mot de passe.

Current firmwares :

 - Thor :  2003a (version Blonde_12boards.2.??.sof) en dur
 - ASMs: 140007

Interventions : 

  - 2 fev 2017 (first run to have this change applied is run21):

      - The two quartets that were changed on jan 31 (220->223 and 224->227) have new HV : 1000 V for both of them (rather than 1050 V previously)

  - 31 janvier 2017 (first run to have this change applied is run16) :

      - replacement of two quartets that had chronic problems : 220->223 and 224->227

  - mi-janvier 2017 (first run to have this change applied should be run2 or maybe run1, not sure) : 

      - HV for channels 220->224 (HV5(4,15)) has been raised from 1136 to 1220

      - HV for channels 200->203 (HV15(4,10)) has been raised from 1099 to 1150



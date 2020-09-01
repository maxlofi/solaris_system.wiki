# Welcome to the solaris_system wiki!

> This projet will compile some script for Solaris system by display system health and help you to find issue on your system.

## Exemple de sortie sur Solaris 10


![script_exemple](http://pix.toile-libre.org/upload/original/1598829036.png)

```
#Socle Naboo  . system boot Aug 14 00:12 -  - Fri Aug 14 21:16:49 CEST 2020
[|||||||||||||||||||||||||||||  ] 99 %  % idle 
* (91.00 % swap dispo )   5001344 Kb swap disponible sur 5466732 kb
[|||||||||||||||||||||||||||    ] 91.00 % swap dispo
* 72.4692 % memoire libre (8092 total)
[|||||||||||||||||||||          ] 72.4692 % ram dispo
x erreurs Pages ( 42 )
x Interruptions par seconde ( 623 )
x Appels system par seconde ( 549 )
x Taux de changement de contexte CPU ( 386 )
* Pas de connexion CLOSE_WAIT
* Pas de proc zombie
all pools are healthy
1 pool zfs,0 offline/degrade
* Aucune erreurs dans les fichier de log
x Mem stat :
Free (freelist) 1514609 5916 73%
* Processus utilisant le plus de CPU:
  1855 max        68M   17M sleep   59    0   0:04:00 0.1% mixer_applet2/1
  1876 max       171M   66M sleep   59    0   0:04:00 0.1% java/20
* Processus utilisant le plus de RAM:
   717 noaccess  158M  117M sleep   59    0   0:02:23 0.0% java/18
  1876 max       171M   66M sleep   59    0   0:04:00 0.1% java/20
* Processus utilisant le swap
158 Mbytes -> Proc /proc/717
171 Mbytes -> Proc /proc/1876

```
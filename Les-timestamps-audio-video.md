Voici un tentative - en français - d'explication des timestamps afin d'utiliser au mieux l'outil viewTS.
Pourquoi le français! Car les anglophones ont la chance d'avoir pléthore de documentation et de spécification à leur disposition.

Les timestamps sont appelés ainsi car ils tamponnent (stamp) le flux audio/video par une donnée temporelle (time).
De façon périodique l'encodeur inclue ces indicateurs de temps dans les données.
Les timestamps sont de 3 types : PCR, PTS, DTS.

# PCR
La référence de temps est le PCR pour un flux audio/video. C'est simplement un compteur qui s’incrémente sur la base d'une horloge à 27MHz. Cette horloge permet de retrouver dans le décodeur la même base de temps que dans l'encodeur. 

PCR : Program Clock Reference

Les PCR sont disponibles dans l'adaptation field du packet TS.
Très souvent, voire toujours, sur le PID vidéo. Mais ce n'est pas obligatoire.

# DTS et PTS
Pour la vidéo les indicateurs indiquent le temps ou une image doit être décodée (DTS) et le temps ou elle doit être affichée (PTS). Pour un flux vidéo on a besoin du DTS car les images ne sont pas transmises dans l'ordre. Il faut donc savoir quand les décoder.

Pour l'audio ou les sous-titres les données sont transmises dans l'ordre donc pas besoin de DTS.
Les PTS et DTS sont des compteurs qui s’incrémentent sur la base d'un compteur à 90kHz. Ces valeurs se basent sur l'horloge à 27MHz reconstitué dans le décodeur grâce aux PCR.

DTS : Decoding timestamp
PTS : Presentation timestamp

Les DTS sont toujours avant les PTS. Logique.
Cela permet de façon indirecte de synchroniser les flux entre eux:
* Synchroniser les audios avec la vidéo.
* Synchroniser les sous-titres avec la vidéo.

Les PTS et les DTS se retrouvent dans le PES header.

Internal Guider est un plugin N.I.N.A. dédié au guidage. 
En plus des fonctionnalités déjà présentes dans la plupart des logiciels de guidage, Internal Guider propose également un mode "IA" (guidage adaptatif), un mode "Caméra unique" permettant de faire du guidage sans caméra de guidage, un réglage automatique du gain et une intégration complète à N.I.N.A.

La dernière version se trouve ici : https://drive.google.com/file/d/1bjZRbkg-mgQCn6SLtM6hYLi0r8DpG-X1/view?usp=sharing 

Détail des fonctionnalités :

Guidage
 	Guidage sur 1 à 6 étoiles, avec étoile de secours
 	Correcteur proportionnel avec agressivité, hystérésis et impulsion maximale réglables par axe
 	Mouvement minimal réglable (pas de correction sous le bruit)
 	Correction intégrale en Dec contre les dérives constantes
 	Guidage Dec activable, sens Auto, Nord seul ou Sud seul
 	Compensation optionnelle du jeu en Dec
 	PEC logiciel : enregistrement de la courbe d'erreur périodique RA et anticipation, avec recherche automatique de la phase
 	Mode IA : réglage automatique par rejeu du guidage sur le mouvement réel de l'étoile, avec vérification sur le ciel et retour automatique en arrière
 	Correction entre les poses : recalage du champ après chaque pose de lumière et mesure de la dérive, pour une caméra unique (non validée sur le ciel)
 	Pause automatique en cas de nuage, reprise au retour des étoiles
 	Dither compatible avec le séquenceur NINA
  
Calibration et monture
 	Calibration automatique des deux axes, avec diagnostic du jeu mécanique
 	Calibration mémorisée par côté du pilier
 	Retournement au méridien : calibration déduite de l'autre côté, inversion automatique du sens Dec, rattrapage rapide

Caméra et image
 	Caméras de guidage ASCOM ou natives NINA, gain et pose mémorisés par caméra
 	Caméra unique (guidage et imagerie sur la même caméra) : aperçu à partir des images de NINA
 	Bibliothèque de darks appliquée automatiquement, par pose et par gain
 	Gain automatique : le gain le plus élevé sans étoile saturée, à la demande ou au lancement
 	Aperçu en direct avec étoiles repérées, zoom et contraste
 	Choix de l'étoile à la souris ou automatique

Suivi de la qualité
 	Graphique RA/Dec en pixels ou secondes d'arc, RMS en direct
 	Graphique et RMS aussi dans l'onglet Guidage de NINA
 	Journal CSV de chaque guidage et journal des calibrations

Aide au réglage
 	Assistant de guidage : dérive, seeing, erreur périodique, alignement polaire, jeu en Dec
 	Réglages suggérés applicables en un clic
 	Sauvegarde et chargement de la configuration complète dans un fichier
 	Mode simulation pour essayer le plugin sans ciel


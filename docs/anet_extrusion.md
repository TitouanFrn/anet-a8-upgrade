# 2. Extrusion, Hotend et Transmission

[← Retour au projet](../README.md)

Anet A8 Modifiée - Dossier d'Optimisation

## Objectif et Améliorations

Cette section regroupe toutes les modifications apportées au système d'alimentation en filament, à la tête de chauffe ainsi qu'à la cinématique de déplacement pour éliminer les vibrations, les blocages et les pertes de pas.

## Détail des Modifications

- **Hotend E3D V6 Tout-Métal :**  
  Remplacement de la tête d'origine par une buse et un corps de chauffe E3D V6 tout en métal. Cela permet d'imprimer à des températures plus élevées (idéal pour l'ABS, le PETG ou les filaments techniques), d'éliminer les risques de dégradation du tube PTFE dans la zone de chauffe, et de réduire drastiquement les problèmes d'obstruction et de filage (stringing).
- **Configuration Bowden et Extrudeur Titan :**  
  Déportation du moteur d'extrusion de l'axe X pour alléger considérablement le chariot mobile et gagner en vitesse d'impression.  
  Utilisation d'un tube en PTFE de haute qualité (type Capricorn/TPU) pour acheminer le filament depuis un support de bobine déporté équipé de roulements à billes, supprimant ainsi les frottements parasites (friction/binding) et l'effet de balourd.
- **Courroies renforcées en fibre de verre :**  
  Remplacement des courroies d'origine bas de gamme sujettes à l'élasticité par des courroies armées en fibre de verre. Résultat : réduction du bruit de fonctionnement, diminution de la charge sur les moteurs pas-à-pas et gain net en fluidité et précision de positionnement.
- **Tendeurs de courroie (Axes X & Y) :**  
  Ajout de tendeurs mécaniques imprimés en 3D permettant d'ajuster facilement et précisément la tension des courroies pour éviter tout saut de pas ou jeu dans les mouvements.

> **Bilan technique :** Le passage à un système Bowden couplé à l'extrudeur Titan et à des courroies armées permet d'atteindre des vitesses d'impression nettement supérieures tout en améliorant la netteté des parois.

# 1. Sécurité et Fiabilité Électrique

[← Retour au projet](../README.md)

Anet A8 Modifiée - Dossier d'Optimisation

## Objectif et Enjeux de Sécurité

La sécurité électrique est la modification la plus critique à apporter sur une imprimante 3D Anet A8 d'origine. Conçue à l'origine avec des composants économiques, sa carte mère est connue pour présenter des risques majeurs d'incendie sous forte charge thermique.

## Modifications et Solutions Apportées

- **Intégration de modules MOSFET externes :**  
  *Problématique :* La carte mère d'origine de l'Anet A8 souffre d'une conception sous-dimensionnée au niveau des pistes d'alimentation du lit chauffant et de la cartouche de chauffe, présentant un risque élevé de surchauffe et de combustion des connecteurs (le fameux problème des connecteurs verts fondus).  
  *Solution :* Ajout de deux modules MOSFET dédiés (un pour le lit chauffant, un pour la buse) pour délester la carte mère en gérant la puissance de commutation directement depuis l'alimentation.
- **Refonte du câblage et réfection des soudures :** Reprise complète des soudures sur la carte mère d'origine pour accueillir les nouveaux composants, sécuriser les arrivées de courant et fiabiliser les liaisons électriques.
- **Alimentation fiabilisée :** Utilisation d'un bloc d'alimentation capable de fournir le courant nécessaire sans chute de tension sous forte charge.
- **Interrupteur général :** Ajout d'un interrupteur physique en amont pour couper l'alimentation secteur proprement et en toute sécurité.

> **Rappel de sécurité :** Ne jamais laisser une imprimante 3D de première génération fonctionner sans surveillance, même après l'installation des MOSFETs et la mise à jour des sécurités thermiques dans le firmware Marlin.

# 4. Électronique, Capteurs et Firmware

[← Retour au projet](../README.md)

Anet A8 Modifiée - Dossier d'Optimisation

## Objectif et Améliorations

Cette partie détaille la mise à niveau des capteurs de précision, l'organisation du câblage de la carte et la refonte complète du firmware pour exploiter le nouveau matériel en toute sécurité.

## Détail des Modifications

- **Mise à niveau automatique (Capteur 3D Touch / BLTouch) :**  
  Installation d'un capteur de palpage tactile pour cartographier automatiquement les éventuels défauts de planéité du plateau avant chaque impression (Auto-Bed Leveling), éliminant ainsi les calages manuels fastidieux.
- **Circuit imprimé de connexion arrière (PCB) :**  
  Création et intégration d'un circuit imprimé sur l'arrière de la machine pour centraliser et connecter proprement les différents périphériques (fins de course, capteur 3D Touch, ventilateurs).
- **Boîtier de protection électronique :**  
  Impression 3D d'un boîtier sur mesure regroupant et protégeant à la fois la carte mère et les modules MOSFET externes, intégrant une ventilation adéquate pour éviter toute surchauffe des composants de puissance.
- **Refonte complète du Firmware (Marlin) :**  
  Modification, configuration et compilation d'un nouveau firmware de type Marlin :  
  - Ajustement des sécurités thermiques (prise en compte des MOSFETs et des seuils de température du nouveau Hotend E3D V6).  
  - Recalibrage des intensités de chauffe et des profils PID.  
  - Modification complète de la cinématique et des dimensions suite à l'intégration du chariot personnalisé et du système Bowden.  
  - Déclaration, activation et configuration précise des offsets du capteur 3D Touch.  
  - Campagnes de tests approfondis (tests de vitesse, d'accélération et de montée en température) pour optimiser le compromis qualité/vitesse.

> **Bilan logiciel :** Le passage à un firmware Marlin moderne doté des sécurités thermiques actives et du palpage automatique garantit une fiabilité et une autonomie d'impression sans commune mesure avec le firmware d'origine.

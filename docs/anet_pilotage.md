# 5. Interface, Connectivité et Pilotage

[← Retour au projet](../README.md)

Anet A8 Modifiée - Dossier d'Optimisation

## Objectif et Améliorations

Cette section détaille l'intégration des solutions de pilotage moderne et sans fil, supprimant la dépendance aux cartes SD physiques et transformant l'imprimante en une machine connectée intelligente.

## Détail des Modifications

- **Intégration d'un Raspberry Pi 4 :**  
  Connexion d'une carte Raspberry Pi 4 à l'imprimante pour faire tourner un serveur d'impression local (type OctoPrint / Klipper).  
  Suppression totale de l'utilisation des cartes SD physiques : l'envoi des fichiers G-code, le lancement des impressions et le monitoring se font désormais directement via une interface Web locale en Wi-Fi.
- **Écran tactile de contrôle :**  
  Remplacement de l'écran LCD 12864 d'origine par un écran tactile moderne et ergonomique, offrant une navigation plus intuitive dans les menus de maintenance, de chauffe et de réglage en direct au plus près de la machine.
- **Interrupteur physique déporté :**  
  Ajout d'un interrupteur de mise sous tension ergonomique et sécurisé pour un accès direct et rapide sans avoir à manipuler les câbles d'alimentation secteur.

> **Bilan ergonomique :** L'association d'un serveur d'impression embarqué (Raspberry Pi 4) et d'un écran tactile moderne simplifie grandement l'interaction quotidienne avec l'imprimante tout en ouvrant la voie au monitoring à distance.

# 6. Configuration de la Raspberry Pi et d'OctoPrint

[← Retour au projet](../README.md)

Anet A8 Modifiée - Dossier d'Optimisation

## 2. Connexion Physique et Liaison Série

- **Liaison USB :** Connexion de la Raspberry Pi 4 au port USB de la carte mère de l'Anet A8 via un câble USB blindé (pour éviter les interférences électromagnétiques du lit chauffant).
- **Gestion du 5V (Courant parasite) :** Obturation de la broche 5V du câble USB (via un morceau de ruban adhésif Kapton) pour que seule la ligne de données et la masse soient actives, évitant que la Pi n'alimente la logique de la carte mère inter-sessions.
- **Vitesse de communication :** Configuration du port série dans OctoPrint à 115200 bauds.

## 3. Intégration de l'Écran Tactile (OctoDash)

- **Installation d'OctoDash :** Interface graphique tactile connectée via l'API d'OctoPrint.
- **Affichage :** Raccordement d'un écran tactile compatible (5 ou 7 pouces HDMI + USB) sur la Raspberry Pi 4.
- **Fonctionnalités :** Pilotage des axes/températures, lancement/pause/annulation des impressions, et suivi de l'avancement.

## 4. Paramètres d'Impression & Slicer

- **Profil d'impression :** Volume utile paramétré à `220 x 220 x 240 mm`.
- **Rétraction (Système Bowden) :** Distance réglée entre 4 et 5 mm à une vitesse d'environ 40 à 45 mm/s.
- **Plugins OctoPrint essentiels :**  
  - *Resource Monitor :* Surveillance CPU et température de la Pi 4.  
  - *Bed Level Visualizer :* Carte topographique interactive de la planéité du plateau via le capteur 3D Touch.  
  - *Cancel Object :* Annulation d'une pièce spécifique en cours d'impression si elle se décolle, sans stopper le reste du plateau.

# Dossier d'Optimisation et de Fiabilisation : Anet A8 Modifiée

> Projet d'ingénierie documenté sur mon portfolio : **https://titouanfrn.github.io/anet.html**
> Mots-clés : Impression 3D, Marlin, OctoPrint, Raspberry Pi, E3D V6, BLTouch

Amélioration des performances, de la vitesse, de la précision et de la sécurité globale.

## Présentation du Projet

Ce dossier répertorie l'ensemble des modifications matérielles, électroniques et logicielles apportées à l'imprimante 3D Anet A8 d'origine afin d'accroître ses performances, sa vitesse, sa précision géométrique et sa sécurité globale.

## Domaines d'Optimisation

[1. Sécurité et Fiabilité Électrique](docs/anet_securite.md)

Intégration de modules MOSFET externes, refonte du câblage, alimentation fiabilisée et interrupteur général.

[2. Extrusion, Hotend et Transmission](docs/anet_extrusion.md)

Hotend E3D V6 Tout-Métal, configuration Bowden avec extrudeur Titan, courroies renforcées en fibre de verre et tendeurs.

[3. Châssis et Stabilité Mécanique](docs/anet_chassis.md)

Chariot personnalisé, chaîne de guidage, renforts structurels du châssis et support de plateau magnétique.

[4. Électronique, Capteurs et Firmware](docs/anet_electronique.md)

Mise à niveau automatique (3D Touch / BLTouch), PCB de connexion, boîtier de protection et refonte du firmware Marlin.

[5. Interface, Connectivité et Pilotage](docs/anet_pilotage.md)

Intégration d'un Raspberry Pi 4, écran tactile de contrôle et interrupteur physique déporté.

[6. Configuration de la Raspberry Pi et d'OctoPrint](docs/anet_octoprint.md)

OctoPi, liaison série blindée, interface OctoDash et profils de tranchage (Cura / Orca Slicer).

---

## Auteur

Titouan Fourneau, étudiant ingénieur en systèmes embarqués à l'ESIEE Paris
([LinkedIn](https://www.linkedin.com/in/titouan-fourneau-4245a0288/) · [Portfolio](https://titouanfrn.github.io)).

## Licence

Distribué sous licence MIT, voir [LICENSE](LICENSE).

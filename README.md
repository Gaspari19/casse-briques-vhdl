# Casse-briques en VHDL contrôlé par caméra

Un casse-briques entièrement en VHDL sur la carte Zybo Z7-20. La raquette suit un objet rouge filmé par une caméra, et le jeu est dessiné par-dessus l'image en direct, sans processeur ni mémoire d'image.

![Une partie en cours](images/ecran.png)

*Image calculée en simulation par les modules VHDL du projet, sans la caméra en fond.*

Projet d'équipe du cours GIF-4202, Université Laval, automne 2026. Gaspari Mekogtso Labissinie était responsable du moteur de jeu, [`game_physics.vhd`](src/game_physics.vhd).

## Fonctionnalités

- Détection d'un objet rouge dans le flux HDMI, avec un seuil réglable selon l'éclairage
- Mur de 64 briques, dont les quatre rangées du haut demandent deux coups
- Rebond sur la raquette avec un angle qui dépend du point d'impact
- Balle qui accélère toutes les 8 briques cassées, sur 3 paliers
- Score, trois vies, pause, écrans d'accueil et de fin
- Départ par bouton ou en montrant un objet bleu à la caméra
- Affichage qui s'adapte à la résolution reçue

## Le moteur de jeu

`game_physics.vhd` calcule la position de la raquette et de la balle, les collisions et l'état du mur.

- **Une mise à jour par image.** L'état ne change qu'au début de chaque image, donc rien ne bouge pendant l'affichage.
- **Raquette lissée.** Elle se rapproche de l'objet détecté d'un nombre limité de pixels par image, ce qui évite les tremblements. Si l'objet disparaît, elle reste en place.
- **Mur en vecteur de bits.** Chaque brique est un bit d'un vecteur de 64 bits. Un second vecteur retient les briques abîmées.
- **Aucune division.** Les tailles sont obtenues par des divisions par des puissances de 2, donc par simple sélection de bits.

## Architecture

```
HDMI IN → dvi2rgb → top_breakout → rgb2dvi → HDMI OUT
```

| Module | Rôle |
|---|---|
| `top_breakout` | Relie tous les modules |
| `compteur_pixels` | Position du pixel courant et taille de l'image |
| `geometrie` | Taille et position des briques, de la raquette et de la balle |
| `detection_couleur` | Position de l'objet rouge, présence de l'objet bleu |
| `game_physics` | Raquette, balle, collisions et briques |
| `game_fsm` | États du jeu : accueil, jeu, vie perdue, pause, gagné, fin |
| `score_vies` | Score en BCD et nombre de vies |
| `anti_rebond` | Lecture des boutons |
| `renderer` | Couleur de chaque pixel |
| `affichage_texte`, `ligne_texte`, `rom_police` | Textes à l'écran |
| `pkg_jeu` | Types et constantes partagés |

## Commandes

| Commande | Effet |
|---|---|
| BTN0 ou objet bleu | Commencer une partie |
| BTN1 | Pause |
| BTN3 | Réinitialisation |
| SW0 | Afficher la caméra en fond |
| SW1 | Effet miroir |
| SW3-SW2 | Seuil de détection du rouge |
| LD0, LD1 | Objet rouge, objet bleu détecté |
| LD2-LD3 | Vies restantes, en binaire |

## Résultats

Implémentation avec Vivado 2023.1 :

| Mesure | Valeur |
|---|---|
| LUT | 2610 (4,9 %) |
| Registres | 1176 (1,1 %) |
| BRAM et DSP | 0 |
| Marge de timing (WNS) | 0,87 ns |
| Puissance estimée | 0,56 W |

Les quatre bancs d'essai se terminent sans erreur avec GHDL 4.1.

## Simuler

Avec [GHDL](https://github.com/ghdl/ghdl), depuis la racine du dépôt :

```
ghdl -i --std=93 -C src/*.vhd tb/*.vhd
for t in tb_l1_chaine_video tb_l2_detection tb_l2_physique tb_l3_jeu; do
  ghdl -m --std=93 -C $t && ghdl -r --std=93 -C $t
done
```

## Essayer sur la carte

Il faut une Zybo Z7-20, une source vidéo HDMI et un écran. Le fichier `bitstream/casse_briques.bit` se charge avec le Hardware Manager de Vivado.

Pour reconstruire le projet dans Vivado 2023.1, il faut la [bibliothèque d'IP de Digilent](https://github.com/Digilent/vivado-library), qui fournit `dvi2rgb` et `rgb2dvi`. Ajoutez `src/` et `constraints/` au projet, puis exécutez `scripts/HDMI_bd.tcl` pour recréer le Block Design.

## Origine

Le [dépôt de l'équipe](https://github.com/philixxim/casse-brique_camera_zybo) contient les quatre livrables du projet. Cette version reprend le dernier.

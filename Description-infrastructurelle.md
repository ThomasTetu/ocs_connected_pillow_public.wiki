# Description Infrastructurelle

## Capteurs
| Capteur | Qté | Description | Matériel et coût | Connexion |
|:---:|:---:|:---:|:---:|:---:|
| Accéléromètre | 1 | Permet de détecter les mouvements de la personne pendant qu'elle dort pour analyser les phases de sommeil |  [Accéléromètre 3 axes Grove 101020054](https://www.gotronic.fr/art-accelerometre-3-axes-grove-101020054-18957.htm) - 10,40 € TTC | I2C |
| Détecteur de niveau sonore | 1 | Permet de détecter l'intensité sonore à proximité de l'oreiller. Utilisé pour contrôler le niveau de ronflements autorisé. |  [Capteur sonore Grove 101020063](https://www.gotronic.fr/art-capteur-sonore-grove-101020063-20631.htm) - 6,20 € TTC | Analogique |
| Humidité et température | 1 | Pour l'analyse du sommeil, permet de connaître l'humidité et la température ambiante de la pièce. |  [Capteur de T° et d'humidité Grove 101020019](https://www.gotronic.fr/art-capteur-d-humidite-et-de-t-grove-101020019-18964.htm) - 11,75 € TTC | Digital |
| Microphone | 1 | Permet la communication téléphone | [Mini Microphone USB](https://www.adafruit.com/product/3367) - 6,70€ TTC | USB Low Energy |

## Actionneurs
| Actionneur | Qté | Description | Matériel et coût | Connexion |
|:---:|:---:|:---:|:---:|:---:|
| Hauts-parleurs | 1 | Pour jouer une berceuse, un son d’ambiance, une alarme de réveil. Ou écouter de la musique, avoir le son du téléviseur, ou encore recevoir un appel téléphonique. | [Mini External USB Stereo Speaker](https://www.adafruit.com/product/3369) - 14,10€ TTC | USB Low Energy |
| Vibreur | 1 | Pour le réveil ou les ronflements. | [Module vibreur Grove 105020003](https://www.gotronic.fr/art-module-vibreur-grove-105020003-19026.htm) - 3,30 € TTC | Digital |

## Schéma infrastructurel
### Schéma 1
![Schéma 1](https://github.com/ThomasTetu/ocs_connected_pillow_public/blob/master/Documentation/Assemblage2_Sch%C3%A9ma.jpg)
### Schéma 2
![Schéma 2](https://github.com/ThomasTetu/ocs_connected_pillow_public/blob/master/Documentation/Assemblage3_Sch%C3%A9ma.jpg)
### Prototype Finale
![Proto Final](https://github.com/ThomasTetu/ocs_connected_pillow_public/blob/master/Documentation/Assemblage4_Overview.PNG)

## Environnement de développement
* **Plateforme :** [Node-red](https://nodered.org/)
* **Interface :** HTML/CSS/JS

## Librairies

## Connectivité matérielle (matériel)

Connexion wifi pour l'accès aux services, connexion Bluetooth pour l'accès aux haut-parleur.

## Connectivité logicielle (middleware)